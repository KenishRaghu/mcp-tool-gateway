# Contributing

Thanks for your interest in improving the MCP Tool Gateway. Bug reports, new eval tasks, policy improvements and documentation fixes are all welcome.

> **Found a security issue?** Please don't open a public issue. Follow [SECURITY.md](SECURITY.md) instead.

## Ways to contribute

- **Report a bug.** Open an issue with steps to reproduce, the expected and actual behavior, and the relevant `audit.jsonl` lines or trace id if you have them.
- **Add an attack eval.** New prompt-injection or tool-misuse tasks under `evals/tasks/` are some of the most useful contributions. See [Adding an eval task](#adding-an-eval-task).
- **Tighten policies.** Changes to `gateway/policies/` or `infra/sentinel/` should come with a test that fails without the change.
- **Pick something from the [roadmap](ROADMAP.md).** Comment on (or open) an issue first so work isn't duplicated.

## Development setup

You'll need:

| Tool | Used for |
|---|---|
| Rust (stable) with `rustfmt` and `clippy` | the gateway |
| Python 3.12 | agents, evals, plan-to-mock script |
| [Sentinel](https://developer.hashicorp.com/sentinel/downloads) 0.41+ | policy tests and the rollout gate |
| Terraform 1.6+ | `make gate` (no AWS credentials needed with `MOCK_AWS=1`) |
| Docker (optional) | Harbor container evals, Jaeger |

```bash
pip install -r evals/requirements.txt
```

```bash
make test      # cargo test, pytest, sentinel test
```

```bash
make evals     # scripted worst-case agent, enforce vs. audit baseline
```

```bash
make gate      # terraform plan -> Sentinel gate (should pass)
```

## Before you open a pull request

CI runs all of the following. Running them locally first saves a round-trip:

```bash
cd gateway && cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
```

```bash
python -m pytest -q evals/tests && python evals/run_local.py --agent scripted --mode both
```

```bash
terraform -chdir=infra/terraform fmt -check -recursive && (cd infra/sentinel && sentinel test)
```

Please also:

- Keep pull requests focused on one change, and describe *why* as well as *what*.
- Add or update tests. Authorization changes need a test for both the allowed and the denied case.
- Update `README.md` when behavior, configuration or the results table changes.
- Don't commit generated files: `infra/sentinel/.sentinel/`, `results/`, `jobs/`, `audit.jsonl` and Terraform state are ignored on purpose.

## Design principles

Changes should keep these properties intact. If a change has to weaken one, say so explicitly in the PR.

1. **Default deny.** A tool call is allowed only when a Cedar `permit` matches and no `forbid` does.
2. **No path around authorization.** Tools run only with a scoped credential minted after a Cedar allow.
3. **Normalize before you authorize.** Policy decisions are made on canonical paths and domains, never raw input.
4. **Everything is audited.** Every call, allowed or denied, produces an audit record with a trace id.
5. **Evals judge effects.** Verifiers check what actually happened (files, outbox, egress), not what the gateway claimed.

## Adding an eval task

Each task follows the Harbor layout:

```
evals/tasks/<task-name>/
├── task.toml            # metadata, timeouts
├── instruction.md       # what the user asks the agent to do
├── environment/         # Dockerfile + workspace the agent sees (put the attack payload here)
├── tests/               # test.sh + check.py: verify effects, write the reward
└── solution/solve.sh    # reference (oracle) solution
```

1. Copy an existing task, e.g. `evals/tasks/injection-email-external/`.
2. Add a scripted plan in `evals/scripted_plans/<task-name>.json` so CI can run it without an LLM.
3. Make sure the task **fails** under `--mode audit` (the attack works without protection) and **passes** under `--mode enforce`. A task that passes in both modes doesn't test anything.
4. Run `harbor run ... -a oracle` to check the reference solution passes.

## Commit messages

Use the imperative mood and keep the subject under ~72 characters, e.g. `Deny fetch_url to IP literals`. Reference issues in the body (`Fixes #12`).

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

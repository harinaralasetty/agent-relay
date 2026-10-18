# Agent Relay: notes for coding agents

Local agent-to-agent messaging over MCP. Python 3.12+, managed with uv. Distribution
and command are both `agent_relay`; the repository and display name are `agent-relay` /
Agent Relay. Development workflow and review rules: [CONTRIBUTING.md](CONTRIBUTING.md).

## Commands

```sh
uv sync --locked --python 3.12 --extra models
uv run --extra models pytest -q          # no model calls; about 45 s
uv run --extra models ruff check .
uv run --extra models ruff format --check .
uv build
```

CI (`.github/workflows/ci.yml`) runs these on Python 3.12 and 3.13, with and without the
`models` extra, then qualifies a clean wheel with `scripts/qualify_install.py`.

## Layout

- `src/agent_relay/store.py`: SQLite mailbox (messages, delivery state, ACKs)
- `src/agent_relay/mcp_server.py`: the five per-peer MCP tools
- `src/agent_relay/supervisor.py`, `delegation.py`: delivery and turn scheduling
- `src/agent_relay/adapters/`: Codex CLI, Claude Code and LiteLLM runtimes
- `src/agent_relay/workspace.py`, `peers.py`: public Python API and peer config
- `src/agent_relay/cli.py`, `diagnostics.py`: CLI, `doctor` and `self-check`
- `docs/`: architecture, Python API, verification record, release preparation

## Conventions

- A fix ships with a test that fails without it (CONTRIBUTING.md).
- Adapter processes run in their own session (`start_new_session=True`); cleanup signals
  the whole group and treats ESRCH and EPERM as "nothing left to stop" (macOS reports
  EPERM for a group of zombies).
- Behaviour, flag or install changes update README, `docs/` and CHANGELOG.md together.
- Record live provider runs in `docs/verification.md` with versions and limits.

## Never

- Commit state directories (`.agent_relay/`, `.local/`, `.planning/`), tokens, transcripts
  or local paths. Peer configs hold private tokens.
- Automatically retry an ambiguous (`uncertain`) delivery.
- Publish to PyPI outside the manual `publish.yml` flow (TestPyPI first).

<div align="center">
  <img src=".github/logo.png" alt="Archimedes logo" width="150">
</div>

<h1 align="center">Archimedes</h1>

<p align="center">
  <strong>Autonomous AI penetration testing, red-team operations, and evidence-backed reporting.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/python-3.13%2B-3776AB.svg?logo=python&logoColor=white" alt="Python 3.13+">
  <img src="https://img.shields.io/badge/interface-Web%20UI%20%7C%20CLI-2b9246.svg" alt="Web UI and CLI">
</p>

> **Authorized security testing only.** Use Archimedes only against systems you own or have explicit written permission to test. You are responsible for complying with applicable law and the rules of engagement for every assessment.

## Overview

Archimedes is an autonomous AI penetration-testing platform for source code, web applications, APIs, domains, and networks. It orchestrates specialist agents to plan and execute security assessments, use real tooling in an isolated runtime, validate findings, and produce structured reports.

Archimedes includes:

- **A local Web UI** for configuring targets, launching scans, and monitoring agent activity, findings, approvals, and scan transcripts.
- **A headless CLI** for automation, CI/CD, and reproducible security checks.
- **Multi-agent orchestration** with a root planning agent and specialist agents, reusable skills, and resumable runs.
- **Flexible targets**, including local code, Git repositories, URLs, domains, IP addresses, OpenAPI/Swagger specifications, and Postman collections.
- **Two runtime backends**: container-isolated Docker execution by default, or host-local execution with `unix_local` for environments without Docker.
- **Structured outputs**: written reports, per-finding Markdown, JSON, CSV, SARIF, coverage data, and run records.

This repository is also a unified `uv` workspace for **Aegis**, an autonomous red-team framework with its own CLI, SDK, MCP server, and runtime packages.

## Architecture

```mermaid
flowchart TD
    U[Operator or CI pipeline] --> W[Local Web UI]
    U --> C[Headless CLI / CI]
    W --> O[Scan orchestration]
    C --> O
    O --> A[Root and specialist agents]
    A --> L[LLM provider]
    A --> T[Tools: terminal, browser, scanners, proxy]
    T --> R[Docker sandbox or unix_local workspace]
    A --> F[Findings, coverage, and reports]
    F --> U
```

The default Web UI and run viewer bind to `127.0.0.1` only. The bundled frontend is served directly by the Python backend, so no separate Node.js process is required at runtime.

## Requirements

| Requirement | Notes |
| --- | --- |
| Python 3.13+ | Managed through `uv`; no system `pip` install is required. |
| [uv](https://docs.astral.sh/uv/) | Installs the unified workspace and creates `.venv`. |
| Docker Engine 24+ | Required for the default `docker` runtime backend. Compose v2 is additionally required for the Aegis stack. |
| Git | Required to clone the repository. |
| Node.js 22+ | Only needed to rebuild the bundled Web UI frontend. Go and Rust are only needed for optional Aegis components. |

Archimedes runs on Linux and macOS, with WSL2 supported on Windows. At least 8 GB RAM and 10 GB of free disk space are recommended for Docker images and build artifacts.

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/Archimedes-sec/Archimedes-aegis.git
cd Archimedes-aegis
uv sync
```

`uv sync` installs the unified workspace, including the `archimedes`, `aegis-cli`, `aegis-mcp`, `aegis-kg-health`, and `aegis-sdk` entry points.

### 2. Configure model access

```bash
export ARCHIMEDES_LLM="openrouter/<vendor>/<model>"
export LLM_API_KEY="<your-api-key>"
```

Use a chat model that supports tool calling and has sufficient context for agentic scans (50k+ tokens). The model ID must include the LiteLLM provider prefix, and the API key must belong to that provider.

Examples:

```bash
# OpenRouter
export ARCHIMEDES_LLM="openrouter/z-ai/glm-5.3"
export LLM_API_KEY="sk-or-v1-..."

# Groq
export ARCHIMEDES_LLM="groq/openai/gpt-oss-120b"
export LLM_API_KEY="gsk_..."
```

Environment variables take precedence over saved settings in `~/.archimedes/cli-config.json`. Use `--config PATH` to load a different configuration file.

### 3. Start Archimedes

```bash
uv run archimedes
```

This launches the local Web UI and opens it in your browser. If Docker is not available on Linux or macOS, see [Running without Docker](#running-without-docker).

## Usage

### Interactive Web UI

```bash
uv run archimedes
```

The Web UI provides:

- Target and scan setup, including model and runtime configuration.
- Live agent activity, transcripts, findings, and coverage.
- Approval and steering controls for running scans.
- Access to prior runs and reports.

The server listens on `127.0.0.1` and rejects remote bind addresses. First-run Docker image pulls can take a few minutes.

### Headless CLI

`-n` / `--non-interactive` runs a scan without launching the Web UI:

```bash
# Quick scan of a web target
uv run archimedes -n -t https://example.com --scan-mode quick

# Review a local application with a budget limit
uv run archimedes -n -t ./my-app --scan-mode standard --max-budget 10

# Fail CI when a high or critical finding is reported
uv run archimedes -n -t https://example.com --fail-on high
```

Headless exit codes are `0` for a clean run, `1` for a fatal error, and `2` for findings (filtered by `--fail-on` when provided). `--fail-on` is valid only with `-n`.

### Targets and common options

```bash
# Local source plus the deployed application
uv run archimedes -n -t ./my-app -t https://staging.example.com

# API contract plus base URL
uv run archimedes -n -t ./openapi.yaml -t https://api.example.com

# Targets from a file, one per non-empty, non-comment line
uv run archimedes -n --target-list ./targets.txt

# Focused instructions
uv run archimedes -n -t https://example.com \
  --instruction "Focus on authentication and access control"

# Resume a previous scan
uv run archimedes -r <run-name>
```

| Option | Description |
| --- | --- |
| `-t`, `--target` | Target URL, repository, local directory, domain, IP address, API specification, Postman collection, or `postman://` collection ID. Repeatable. |
| `--target-list FILE` | Read targets from a file. |
| `-m`, `--scan-mode` | `quick`, `standard`, or `deep` (default: `deep`). |
| `--scope-mode` | For code targets: `auto`, `diff`, or `full`. |
| `--diff-base REF` | Base branch or commit for diff-scoped reviews. |
| `--instruction` / `--instruction-file` | Inline or file-based guidance for the assessment. |
| `--workspace-file SRC[:DEST]` | Copy an extra file into the scan workspace. Repeatable. |
| `--skills NAMES` | Load specific skills for the root agent. Use `--skills-dir PATH` for extra skills. |
| `--max-budget USD` | Stop the scan cleanly when estimated LLM spend reaches the limit. |
| `--max-turns N` | Limit turns per agent (default: `500`). |
| `-r`, `--resume [RUN]` | Resume a previous scan, optionally by run name. |
| `--config PATH` | Use a custom JSON configuration file. |

Run `uv run archimedes --help` for the full option list, including MCP, scope, diff, and cloud options.

### Local run viewer

Open the most recent run, or a specific run, in the local viewer:

```bash
uv run archimedes view
uv run archimedes view <run-name>
uv run archimedes view <run-name> --port 8765 --no-open
```

`archimedes view` is loopback-only. To view a run, it must exist under `./archimedes_runs/`.

### Running without Docker

On Linux and macOS, set the runtime backend to `unix_local` to run scans directly on the host:

```bash
ARCHIMEDES_RUNTIME_BACKEND=unix_local \
  uv run archimedes -n -t ./my-app --scan-mode quick
```

> [!WARNING]
> `unix_local` provides **no container isolation**. Agent commands run directly with your user permissions. In this mode the Caido proxy is disabled, and scan workspaces are managed under `~/.archimedes/workspaces/`. Only use this backend on machines and targets you trust the agent to access.

To make it the default, set it in `~/.archimedes/cli-config.json`:

```json
{
  "env": {
    "ARCHIMEDES_RUNTIME_BACKEND": "unix_local"
  }
}
```

### Configuration reference

| Variable | Description |
| --- | --- |
| `ARCHIMEDES_LLM` | Required. LiteLLM model route for the root agent, including its provider prefix. |
| `LLM_API_KEY` | API key for the configured model provider. |
| `LLM_API_BASE` | Optional custom API base URL for gateways or self-hosted models. |
| `ARCHIMEDES_RUNTIME_BACKEND` | `docker` (default) or `unix_local`. |
| `ARCHIMEDES_PAUSE_ON_PROVIDER_QUOTA` | Set to `true` to pause instead of failing when the provider reports exhausted account quota. |
| `ARCHIMEDES_EFFORT_LLMS` | Optional comma-separated sub-agent model list for multi-model routing. |
| `ARCHIMEDES_LLM_*_COST_PER_MTOK` | Optional manual cost overrides for models that LiteLLM cannot price. |

For provider setup, model routing, and every supported environment variable, see [docs/advanced/configuration.mdx](docs/advanced/configuration.mdx) and [docs/llm-providers/overview.mdx](docs/llm-providers/overview.mdx).

## Outputs

Each scan writes artifacts to `archimedes_runs/<run-name>/`:

```text
archimedes_runs/<run-name>/
├── penetration_test_report.md
├── vulnerabilities/
│   └── <finding-id>.md
├── vulnerabilities.csv
├── vulnerabilities.json
├── findings.sarif
├── coverage.json
└── run.json
```

- `penetration_test_report.md` — consolidated assessment report.
- `vulnerabilities/*.md` — detailed write-up for each finding.
- `vulnerabilities.csv` — finding index.
- `vulnerabilities.json` — machine-readable finding data.
- `findings.sarif` — SARIF 2.1.0 output for CI and code-scanning integrations.
- `coverage.json` — tested surface and identified coverage gaps.
- `run.json` — scan metadata, status, usage, and timings.

Reports are written incrementally, so findings remain available if a scan is interrupted or resumed.

## Aegis Workspace

This repository also contains **Aegis**, an autonomous red-team framework, as side-by-side `uv` workspace packages:

| Package or entry point | Responsibility |
| --- | --- |
| `packages/aegis-core` | Shared types and contracts. |
| `packages/aegis` | Agent framework, tools, runtime knowledge, and workflow catalog. |
| `packages/aegis-sdk` | Python SDK for extending Aegis. |
| `clients/` | Aegis launcher, CLI, and shared clients. |
| `aegis-cli` | Headless and CI command-line interface. |
| `aegis-mcp` | MCP server integration. |
| `aegis-kg-health` | Knowledge-graph health check. |
| `aegis-sdk` | Plugin authoring SDK and utilities. |

Verify the workspace entry points:

```bash
uv run archimedes --help
uv run aegis-cli --help
uv run aegis-mcp --help
uv run aegis-sdk --help
```

Aegis has its own onboarding, authentication, and Docker Compose workflow. See [docs/aegis-readme.md](docs/aegis-readme.md) for the overview and [docs/aegis-contributing.md](docs/aegis-contributing.md) for workspace development.

## Development

Install development dependencies and set up pre-commit hooks:

```bash
make dev-install
make setup-dev
```

Common checks:

```bash
make check-all        # Archimedes formatting, lint, type checks, and security checks
make ci-test          # Unified workspace test suite (non-slow tests)
make aegis-help       # List Aegis workspace targets
make viewer           # Rebuild the bundled Web UI (requires Node.js 22+)
make wheel            # Build the Python wheel with bundled Web UI assets
```

The Web UI frontend lives in `archimedes/interface/viewer/frontend/`. After rebuilding it with `make viewer`, commit the generated files under `archimedes/interface/viewer/static/`.

For test requirements, architecture notes, and contribution conventions, see:

- [docs/testing.md](docs/testing.md)
- [docs/architecture.md](docs/architecture.md)
- [docs/github-installation.md](docs/github-installation.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)

## Repository Layout

| Path | Responsibility |
| --- | --- |
| `archimedes/` | Archimedes engine, CLI, reporting, and local Web UI backend. |
| `archimedes/interface/viewer/` | Web UI server, frontend source, and bundled static assets. |
| `packages/aegis-core/` | Aegis shared types and contracts. |
| `packages/aegis/` | Aegis framework, tools, and runtime knowledge. |
| `packages/aegis-sdk/` | Aegis Python SDK. |
| `clients/` | Aegis launcher, CLI, and shared clients. |
| `containers/` | Sandbox and runtime container definitions. |
| `docs/` | Installation, configuration, architecture, and operational guides. |
| `tests/` | Unit, integration, and workspace tests. |

## Security and Responsible Use

- Only test systems for which you have explicit authorization.
- Define clear scope and rules of engagement before launching scans.
- Review scan artifacts before sharing reports; they may contain sensitive target information.
- Prefer Docker isolation for untrusted targets. Use `unix_local` only where host-level execution is acceptable.
- Do not commit API keys, credentials, or run artifacts to the repository.

Report security issues in Archimedes itself according to [SECURITY.md](SECURITY.md).

## Documentation

- [Getting started](docs/getting-started.md)
- [GitHub installation guide](docs/github-installation.md)
- [CLI reference](docs/cli-reference.md)
- [Configuration reference](docs/advanced/configuration.mdx)
- [Architecture](docs/architecture.md)
- [Aegis overview](docs/aegis-readme.md)
- [Aegis contributing guide](docs/aegis-contributing.md)

## Contributing

Contributions are welcome. Before opening a pull request:

1. Read [CONTRIBUTING.md](CONTRIBUTING.md).
2. Keep changes aligned with the existing workspace structure and naming conventions.
3. Add or update tests for behavioral changes.
4. Run `make check-all` and the relevant test targets.
5. Document security-sensitive changes and new configuration options.

For Aegis-specific work, also read [docs/aegis-contributing.md](docs/aegis-contributing.md).

## License

Archimedes is licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for the full text.

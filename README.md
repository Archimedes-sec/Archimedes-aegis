# Archimedes

### AI-Powered Autonomous Penetration Testing Framework

**Intelligence-driven security testing.**

Archimedes is an AI-powered penetration testing framework designed to streamline and coordinate security assessments through intelligent automation and collaborative AI agents.

It aims to bring reconnaissance, attack surface mapping, vulnerability discovery, evidence collection, validation, and security reporting into one unified platform.

---

## Overview

Modern penetration testing involves multiple tools, complex workflows, repetitive tasks, and extensive manual validation.

Archimedes aims to simplify this process by combining AI-driven decision-making with established security tools and structured testing workflows.

Rather than functioning as a simple command executor, Archimedes is designed around a coordinated approach to security assessment, emphasizing authorization, validation, evidence integrity, and controlled execution.

## Core Capabilities

- **Autonomous Reconnaissance** — Discover and organize information about authorized targets.
- **Attack Surface Mapping** — Identify and map exposed assets and potential entry points.
- **Vulnerability Discovery** — Coordinate security testing workflows to identify potential weaknesses.
- **Evidence Collection** — Collect and organize technical evidence during assessments.
- **Evidence Validation** — Validate findings and reduce false positives.
- **Collaborative AI Agents** — Distribute assessment responsibilities across specialized agents.
- **Persistent Knowledge** — Maintain relevant assessment context and testing knowledge.
- **Security Reporting** — Organize findings into structured security reports.

## Architecture

Archimedes follows a modular architecture designed to support specialized security operations and coordinated AI-driven workflows.

Its intended operational workflow:

```text
       ARCHIMEDES
            |
      AI Orchestration
            |
    Agent Coordination
            |
   +--------+---------+
   |        |         |
 Recon   Scanning   Analysis
 Agent    Agents     Agents
   |        |         |
   +--------+---------+
            |
    Evidence Collection
            |
     Finding Validation
            |
      Report Generation
```

## Security & Execution Philosophy

Security automation must remain controlled, transparent, and accountable.

Archimedes emphasizes:

- Explicit authorization before security assessments.
- Rules of Engagement (RoE) enforcement.
- Target and scope validation.
- Controlled command execution.
- Execution authorization and permission boundaries.
- Evidence integrity through cryptographic hashing.
- Auditability and execution traceability.

## Technology

Archimedes is designed to integrate with AI models, security tools, and automation components to support penetration-testing workflows.

The exact integrations and requirements depend on the current release.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Archimedes.git
cd Archimedes
```

Follow the installation instructions and dependency requirements documented for the current release.

## Usage

export ARCHIMEDES_RUNTIME_BACKEND=unix_local
export ARCHIMEDES_LLM="YOUR_LLM_NAME"
export LLM_API_KEY="<your-openrouter-api-key>"

uv run archimedes --help

# Launch the TUI
uv run archimedes

# Or run a headless scan
uv run archimedes -n -t https://example.com --scan-mode quick

Only use Archimedes against systems you own or have explicit permission to test.

## Project Goals

Archimedes aims to evolve into a unified autonomous security assessment platform capable of:

- Intelligent reconnaissance.
- Coordinated vulnerability hunting.
- Adaptive security testing.
- Evidence-based vulnerability validation.
- Multi-agent collaboration.
- Reliable and reproducible security reporting.

## Contributing

Contributions, suggestions, bug reports, and improvements are welcome.

Before submitting changes:

1. Review the existing architecture.
2. Preserve existing functionality.
3. Follow the project's coding conventions.
4. Include relevant tests.
5. Document security-sensitive changes.

## Disclaimer

Archimedes is developed for authorized security testing, educational research, and defensive security assessment.

Users are responsible for obtaining appropriate authorization before testing any system.

The developers are not responsible for misuse or unauthorized activities performed using this software.

## License

This project is distributed under the license specified in the repository's `LICENSE` file.

---

<p align="center">
  **ARCHIMEDES**
  <br>
  Intelligence-driven security testing.
</p>

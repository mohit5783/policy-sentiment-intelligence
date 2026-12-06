# Policy Sentiment Intelligence

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Policy Sentiment Intelligence (PSI) is an agent-based system that turns public reaction to a government policy into a weekly or monthly sentiment report for a Malaysian public-sector client. It reads every public mention of a policy from licensed and official sources, labels each one in Malay, English, Chinese and Tamil, computes every figure in code, and drafts a briefing that a human editor approves.

<!-- WAVE 5: architecture diagram, key decisions, key numbers, how to read this repo -->

## What is in this repository

This repository holds the product, design, architecture, AI, evaluation, economics, deployment and operations documents for PSI. The implementation is in progress in a private codebase, and the reports PSI produces belong to the client, so neither source code nor sample reports are published here.

| Area | Documents |
| --- | --- |
| Product | [PRD](docs/01-prd.md) · [Roadmap](docs/roadmap.md) · [Risk register](docs/risk-register.md) · [Glossary](docs/glossary.md) |
| Design | [System design](docs/02-system-design.md) · [Architecture](docs/03-architecture.md) · [Data model](docs/04-data-model.md) · [Decision records](docs/adr/) |
| AI | [Agents](docs/agents/README.md) · [MCP tools](docs/05-mcp-tools.md) · [RAG and context](docs/06-rag-and-context.md) |
| Quality | [Evaluation plan](docs/07-evaluation-plan.md) · [Annotation guidelines](docs/08-annotation-guidelines.md) |
| Economics | [Token economics](docs/09-token-economics.md) |
| Operations | [Deployment strategy](docs/10-deployment-strategy.md) · [Security and threat model](docs/11-security-and-threat-model.md) · [SLOs and observability](docs/12-slos-and-observability.md) · [Runbooks](docs/runbooks/) |

## Author

Designed and led by Mohit Shrivastava.

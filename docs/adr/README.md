# Architecture decision records

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI records each decision that shapes the system as an architecture decision record (ADR): nine so far, all accepted in December 2026. Each ADR states the context, the decision, the alternatives considered and why each was rejected, and the consequences, good and bad. An ADR is never edited to reverse its decision; a new ADR replaces it.

## Format

Every ADR is one file, `NNNN-short-title.md`, numbered in sequence, with these parts in order:

1. `# ADR NNNN: Title`, then the standard status line, then `**Decision status:** Proposed`, `Accepted, <month year>` or `Superseded by ADR NNNN`.
2. **Context**: the forces and constraints, with requirement IDs (FR-x, NFR-x) and risk IDs (R-xx).
3. **Decision**: what is decided, specific enough to build from.
4. **Alternatives considered**: at least three real options, each with what it offers and why it was rejected.
5. **Consequences**: positive and negative, stated honestly.
6. **How we will know it is working**: observable checks, linked to the [evaluation plan](../07-evaluation-plan.md) and the [risk register](../risk-register.md).
7. **Related documents** and **Sources** (cited sources only).

## Proposing a new ADR

1. Copy the structure of the most recent ADR into a file with the next free number.
2. Set the decision status to `Proposed` and open a pull request.
3. The development lead accepts or rejects it in review; on acceptance, the status changes to `Accepted, <month year>` and the ADR joins the table below.
4. If it replaces an earlier decision, set the earlier ADR's status to `Superseded by ADR NNNN`; leave the rest of the earlier ADR unchanged.

## Index

| ADR | Title | Status | Decision |
| --- | --- | --- | --- |
| 0001 | [Licensed and official data only](0001-licensed-and-official-data-only.md) | Accepted, December 2026 | Meltwater API + official platform APIs; no scraping |
| 0002 | [Google Cloud in asia-southeast1 via MyGovCloud](0002-google-cloud-asia-southeast1-via-mygovcloud.md) | Accepted, December 2026 | GCP Singapore, Terraform, move to Malaysian region when live; AWS Malaysia as residency fallback |
| 0003 | [Claude models on Vertex AI, tiered by job](0003-claude-on-vertex-tiered-by-job.md) | Accepted, December 2026 | Haiku labels, Opus analyses and writes, Sonnet critiques; Gemini as evaluated fallback |
| 0004 | [Self-hosted embeddings and reranker](0004-self-hosted-embeddings-and-reranker.md) | Accepted, December 2026 | multilingual-e5-large + bge-reranker-v2-m3 in-region |
| 0005 | [RAG never counts](0005-rag-never-counts.md) | Accepted, December 2026 | All figures from named SQL metrics; RAG only for evidence and grounding |
| 0006 | [A2A between agents, MCP for tools](0006-a2a-between-agents-mcp-for-tools.md) | Accepted, December 2026 | Separate Cloud Run services with signed cards; MCP servers for all data access |
| 0007 | [Deterministic orchestrator and hygiene](0007-deterministic-orchestrator-and-hygiene.md) | Accepted, December 2026 | No LLM in workflow control or bot scoring |
| 0008 | [Batch labelling, 50 mentions per request](0008-batch-labelling-50-per-request.md) | Accepted, December 2026 | Vertex AI Batch, daily, with standard-API catch-up on report day |
| 0009 | [Aggregate-only reporting, enforced in tools](0009-aggregate-only-reporting.md) | Accepted, December 2026 | author_hash only; no individual look-ups; critic identifiability check |

## Related documents

- [PRD](../01-prd.md)
- [System design](../02-system-design.md)
- [Architecture](../03-architecture.md)
- [Risk register](../risk-register.md)
- [Glossary](../glossary.md)

# ADR 0002: Google Cloud in asia-southeast1 via MyGovCloud

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

PSI runs on Google Cloud in asia-southeast1 (Singapore), bought through the MyGovCloud Cloud Framework Agreement (CFA) and defined entirely in Terraform. It moves to Google's Malaysian region when that region opens. If in-country hosting is required first, the same design deploys to the AWS Asia Pacific (Malaysia) Region.

## Context

Three forces shape where PSI runs.

**Procurement.** Malaysian agencies buy public cloud through MyGovCloud's CFA. Its four panel providers are AWS, Google Cloud, Microsoft and Telekom Malaysia. JDN extended the agreement a third time in July 2026, so buying through it needs no new tender.

**Workload shape.** PSI is analytics first. Collection runs briefly each day, labelling runs as one batch job per watch per day, and the report crew runs once a week. Every figure is a named metric over one warehouse. Most hours, nothing runs.

**Residency.** The data is public posts, with author identifiers replaced by `author_hash` at ingest. It is still Malaysian public comment held for a public body, so where it sits needs the client's and JDN's written approval. Google's Malaysia region was still described as upcoming in November 2026. The AWS Asia Pacific (Malaysia) Region (ap-southeast-5) has been open since August 2024.

## Decision

PSI runs on Google Cloud in asia-southeast1, under these terms.

| Element | Decision |
| --- | --- |
| Procurement | MyGovCloud CFA; no new tender |
| Region | asia-southeast1 for every store and service; regional model endpoints, global only with the client's written sign-off |
| Environments | Separate dev, staging and prod projects, all in Terraform |
| Compute | Every agent and in-house MCP server is a Cloud Run service; collectors and the embedding job are Cloud Run jobs |
| Data | BigQuery warehouse; Cloud Storage raw bucket (write-once retention); Cloud SQL for PostgreSQL with pgvector |
| Models | Claude on Vertex AI, with batch jobs reading from and writing to BigQuery ([ADR 0003](0003-claude-on-vertex-tiered-by-job.md)) |
| Perimeter | VPC Service Controls around BigQuery, Cloud Storage and Vertex AI; internal ingress only; Cloud SQL on a private IP |
| Identity | One service account per agent; the Meltwater token in Secret Manager; editor console behind Identity-Aware Proxy and SSO |

Google Cloud is chosen for four reasons:

1. **Procurement.** It is on the CFA panel.
2. **Analytics fit.** BigQuery is the warehouse, and Claude batch jobs on Vertex AI read from and write to it directly, so labelling needs no export or import step.
3. **One perimeter.** Data, models and agents sit in one project behind one set of VPC Service Controls.
4. **Cost shape.** Cloud Run scales every service to zero between runs. Infrastructure has a planning allowance of US$1,000 a month (about RM 4,080) for up to three watches, confirmed in the pricing calculator in Phase 0.

### Residency safeguards

1. Stored data is public posts with salted-hash authors; no handle or display name is stored anywhere in PSI.
2. The client and JDN approve Singapore in writing before go-live. This is a Phase 0 gate condition (R-10).
3. Embeddings and reranking are self-hosted in-region ([ADR 0004](0004-self-hosted-embeddings-and-reranker.md)). Google's data-residency page lists gemini-embedding-001 processing commitments only for the US and EU multi-regions.
4. Each Claude model's availability in asia-southeast1 is confirmed at go-live. A model not offered there uses the global endpoint only with the client's written sign-off, and only for online calls; batch labelling cannot use the global endpoint (R-11).
5. When Google's Malaysian region opens, PSI moves there by redeploy and data copy, after model availability is rechecked per model (R-24).

### Fallback

If in-country hosting is required before Google's Malaysian region opens, the same design deploys to AWS ap-southeast-5. Claude models run on Amazon Bedrock, with Bedrock batch inference for labelling. The warehouse moves to PostgreSQL on Amazon RDS, and the vector store to PostgreSQL with pgvector. Per-model availability in ap-southeast-5 is confirmed before any move; cross-region inference needs the client's written sign-off.

## Alternatives considered

### AWS Asia Pacific (Malaysia) from day one

This keeps every stored row in Malaysia from the first day, and AWS is on the CFA panel.

Not chosen for launch, and kept as the fallback because it remains viable. Choosing it would give up BigQuery as the warehouse and the direct link between BigQuery and Claude batch jobs on Vertex AI. Every named metric would be written for PostgreSQL instead, and the labelling job's input and output path would be rebuilt around Bedrock batch inference. Moving data in-country also does not settle where models run: availability in ap-southeast-5 is confirmed per model, and a missing model needs written sign-off for cross-region inference. If the client or JDN requires in-country hosting, this alternative wins and this ADR is superseded.

### Microsoft Azure

Microsoft is also on the CFA panel, so procurement would be equally simple.

Not chosen. This decision rests on the analytics fit and one perimeter, both built around BigQuery and Vertex AI, and on having one design worked through in full plus one named in-country fallback. A third target platform would be a third design to keep current. This ADR relies on no claim about Azure's regions or model catalogue.

### On-premises or a local provider

Servers in a Malaysian data centre, or a local provider such as Telekom Malaysia from the CFA panel, would place data in-country by construction.

Rejected. PSI would have to run its own warehouse, its own vector store and its own model serving, or send model calls outside that environment. That is a large operations load for a team with one platform engineer (R-28), and owned hardware cannot scale to zero between weekly runs. On-premises hardware also sits outside the CFA, which covers public cloud, so it would need its own procurement.

## Consequences

Positive:

- Procurement follows an existing route, extended in July 2026, with no new tender.
- Labelling reads from and writes to BigQuery directly, and every figure comes from one warehouse.
- One VPC Service Controls perimeter covers data, models and agents.
- Everything in Terraform and containers makes the move to a Malaysian region a redeploy and a data copy, and makes environments rebuildable (NFR-8).
- Spend follows the workload: services idle at zero between runs.

Negative:

- Data sits in Singapore until Google's Malaysian region opens. That is an accepted risk, conditional on written approval (R-10, R-24).
- Regional model endpoints carry a 10% premium over global; every PSI cost figure includes it.
- Named metrics are written in BigQuery SQL, so leaving Google Cloud means rewriting them for PostgreSQL and rebuilding the perimeter and identity (R-26). The AWS fallback is a larger change than a redeploy.
- The fallback is a documented plan, not a running environment, so it is only as current as its last review.

## How we will know it is working

| Check | Where it shows | Risk |
| --- | --- | --- |
| Written approval of Singapore from the client and JDN by the end of Phase 0 | Phase 0 gate | R-10 |
| Every resource's location in Terraform state is asia-southeast1 | Infrastructure check before go-live and at each monthly review | R-10 |
| Staging is rebuilt from Terraform with no manual step before go-live | Release checklist | R-28, NFR-8 |
| A call to BigQuery, Cloud Storage or Vertex AI from outside the perimeter is refused | Perimeter test in staging | R-21 |
| Each Claude model appears in the Vertex AI regional model list, or a written sign-off exists | Phase 0 check, confirmed at go-live | R-11 |
| Monthly bill within the US$1,000 allowance; billing budget alert set at the allowance | Billing dashboard, monthly | R-27 |
| Google's Malaysian region status and the client's in-country requirement reviewed | Monthly review | R-24 |

## Related documents

- [Deployment strategy](../10-deployment-strategy.md)
- [Architecture](../03-architecture.md)
- [Security and threat model](../11-security-and-threat-model.md)
- [PRD](../01-prd.md): NFR-5, NFR-6, NFR-8, D-3, D-6
- [Risk register](../risk-register.md): R-10, R-11, R-21, R-24, R-26, R-27, R-28
- [Roadmap](../roadmap.md): Phase 0
- [Token economics](../09-token-economics.md)
- [ADR 0003: Claude models on Vertex AI, tiered by job](0003-claude-on-vertex-tiered-by-job.md)
- [ADR 0004: Self-hosted embeddings and reranker](0004-self-hosted-embeddings-and-reranker.md)

## Sources

- MyGovCloud CFA providers (Bernama): https://www.bernama.com/en/general/news.php?id=2079174
- CFA third extension (JDN): https://mygovcloudcfa.jdn.gov.my/wp-content/uploads/2026/07/20260706_BPeD_Surat-Pemakluman_kpd_Agensi_Pelanjutan_CFA_Kali_Ke3.pdf
- Google Malaysia region upcoming: https://blog.google/intl/en-my/company-news/inside-google/google-investment-malaysia-digital-infrastructure-november-2026/
- AWS Malaysia region: https://aws.amazon.com/blogs/aws/now-open-aws-asia-pacific-malaysia-region
- Google Cloud data residency: https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/data-residency
- Vertex AI batch for Claude: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch

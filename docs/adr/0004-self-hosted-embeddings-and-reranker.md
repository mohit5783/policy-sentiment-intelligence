# ADR 0004: Self-hosted embeddings and reranker

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

PSI embeds text with multilingual-e5-large and reranks retrieval candidates with bge-reranker-v2-m3, both self-hosted on Cloud Run in asia-southeast1. The deciding reason is residency: Google's data-residency page lists ML processing commitments for gemini-embedding-001 only for the US and EU multi-regions, and every comment passes through the embedding model. Self-hosting also removes the per-token fee and lets PSI test and swap the model against its own Malaysian queries.

## Context

Every retained mention is embedded daily (planning volume: 100,000 mentions a week per watch), with policy clauses, past report sections and the gold set's few-shot pool. Retrieval serves three jobs ([ADR 0005](0005-rag-never-counts.md)): the classifier's 30 nearest gold-set examples per batch, the analyst's evidence, and the writer's and critic's grounding.

Three forces shape the choice.

1. **Residency.** Every store is in asia-southeast1, and the client and JDN approve Singapore in writing before go-live ([NFR-6](../01-prd.md#nfr-6-data-residency), [ADR 0002](0002-google-cloud-asia-southeast1-via-mygovcloud.md)). Embedding outside that region would undo the case the approval rests on, for every comment, every day. A model outside the VPC Service Controls perimeter and the Google Cloud contract bought through MyGovCloud would also need its own terms and its own place in counsel's review.
2. **Malaysian text.** Comments mix Malay, English, Chinese and Tamil, with slang and short forms such as "x", "tak" and "takde". A reply such as "Setuju!" (illustrative) means nothing without its parent post. No public benchmark the design relies on measures retrieval over Malaysian code-switched comments, so the model must be testable on PSI's own labelled queries and replaceable if it fails them.
3. **Cost shape.** Embedding volume grows with mentions, and a viral week can lift a watch to 400,000 mentions ([R-22](../risk-register.md#operations)). A model with no per-token fee, on services that scale to zero, keeps that growth out of the token bill.

## Decision

- **Embedding model.** multilingual-e5-large: MIT licence, 1,024-dimension vectors, 512-token input limit. It expects a prefix on every input: `query:` on search text, `passage:` on stored text.
- **Reranker.** bge-reranker-v2-m3: Apache-2.0, a multilingual cross-encoder that scores a query and a candidate read together.
- **Hosting.** Both run in asia-southeast1 inside the PSI projects. The daily embedding job is a Cloud Run job that runs after hygiene and before the classifier's batch submission, because few-shot examples are found by nearest vector. Query embedding and reranking run in one internal Cloud Run service, `retrieval-models`, which only the retrieval MCP server may call and which scales to zero between runs. Weights are built into the container image and pinned by checksum, so nothing is fetched from an external model hub at run time.
- **Place in retrieval.** After a metadata filter, Postgres full-text search and pgvector results merge by reciprocal rank fusion into the top 50; bge-reranker-v2-m3 keeps the top 10; at most two results per `author_hash` survive ([RAG and context](../06-rag-and-context.md)).
- **Input rules.** Comments are embedded as `passage: Post: <parent post headline> | Comment: <text>`. News articles and long posts are split into paragraph-aligned chunks of 300–450 tokens with a 50-token overlap and a parent id. Lengths are counted with the model's own tokeniser, and a comment whose passage string would pass 512 tokens is chunked under the long-post rule. The retrieval server and the embedding job add the prefixes; no agent writes them.
- **Versioning.** Every vector row stores `embedding_model` (model name and image digest). A query is embedded with the same version as the vectors it searches; versions are never mixed in one search.
- **No silent degradation.** If the reranker is unavailable, the retrieval call fails and the orchestrator's retry applies. Retrieval never returns an unreranked list labelled as reranked.

## Alternatives considered

| Alternative | What it offers | Why rejected |
| --- | --- | --- |
| gemini-embedding-001 on Vertex AI | A managed model under the same contract as Vertex AI; no model serving, no images, no cold starts | Google's data-residency page lists its ML processing commitments only for the US and EU multi-regions, so every comment would be processed without a commitment covering asia-southeast1. Revisited if the page adds asia-southeast1 or Google's Malaysian region. |
| A hosted third-party embedding API | No operations work; a choice of commercial models | Every comment would leave the region and the VPC Service Controls perimeter for a vendor outside the CFA contract. It adds a data processor to counsel's review ([R-08](../risk-register.md#legal-and-governance)) and a credential to guard ([R-21](../risk-register.md#security)). |
| No reranker: hybrid search returns its own top 10 | One fewer model, lower latency, simpler retrieval | Reciprocal rank fusion merges positions from two lists and never reads query and text together. The top 10 is all an agent sees and where quotes come from, so precision there matters most. Phase 1 measures recall@10 with and without the reranker on the same queries; if the reranker adds nothing, this choice is revisited. |
| A larger self-hosted embedding model | Possibly higher scores on public benchmarks | More memory and a longer daily job; a different vector size would change the 1,024-dimension pgvector schema and its HNSW indexes. No evidence of a gain on Malaysian code-switched text. A model that beats e5 on PSI's own queries can replace it through the release gate. |

## Consequences

Positive:

- No comment leaves asia-southeast1 for embedding or reranking, and retrieval does not depend on any hosted model's regional availability ([R-11](../risk-register.md#legal-and-governance)).
- No per-token fee. Hosting falls under the infrastructure planning allowance of US$1,000 a month for up to three watches ([R-27](../risk-register.md#cost)).
- Open licences (MIT, Apache-2.0) cannot be withdrawn by a vendor ([R-26](../risk-register.md#cost)). The same images move with PSI to Google's Malaysian region or to the AWS fallback ([R-24](../risk-register.md#operations)).

Negative:

- **The 512-token limit sets chunk size.** Long articles are split, and meaning that spans chunks is joined only through the parent id.
- **PSI runs models.** Images, memory sizing, cold starts on the first query of report day and security patching fall to the platform engineer, who already owns 13 of the 29 risks ([R-28](../risk-register.md#people)).
- **A model change means re-embedding everything.** Mentions, policy chunks, past report sections and gold-set examples are re-embedded and their HNSW indexes rebuilt alongside the old ones. The switch happens only after the 200 labelled queries pass the release gate; until then the vector store holds two sets of vectors.
- **Prefix mistakes fail quietly.** A missing `query:` or `passage:` prefix lowers retrieval quality without an error, which is why prefixes are added in exactly two places and covered by tests.
- **The embedding job is on the daily critical path.** The classifier waits for it, so a volume spike that lengthens the job delays labelling ([R-22](../risk-register.md#operations)).

## How we will know it is working

| Check | Target or signal | Where it is tracked |
| --- | --- | --- |
| Retrieval recall@10 on 200 labelled queries | 0.85 or higher (release gate), also reported per language so a weak language shows ([R-15](../risk-register.md#model-quality)) | [Evaluation plan](../07-evaluation-plan.md) |
| Reranker contribution | Recall@10 with and without the reranker on the same queries, recorded in the Phase 1 bake-off | [Evaluation plan](../07-evaluation-plan.md) |
| Vectors complete at snapshot | Every mention in the snapshot that passes the retrieval filter has a vector of the current `embedding_model`; any gap is stated by the completeness check | [Report-day runbook](../runbooks/report-day.md) |
| Daily ordering | The embedding job finishes before the day's classifier batch is submitted | [SLOs and observability](../12-slos-and-observability.md) |
| Residency | No embedding or reranking traffic leaves the perimeter; no call to an external model host | [Security and threat model](../11-security-and-threat-model.md) |
| Cost | Monthly infrastructure bill within the allowance ([R-27](../risk-register.md#cost)) | [Token economics](../09-token-economics.md) |

## Related documents

- [PRD](../01-prd.md): NFR-6 data residency
- [System design](../02-system-design.md)
- [RAG and context](../06-rag-and-context.md)
- [Data model](../04-data-model.md)
- [Evaluation plan](../07-evaluation-plan.md)
- [Deployment strategy](../10-deployment-strategy.md)
- [Risk register](../risk-register.md)
- [ADR 0002](0002-google-cloud-asia-southeast1-via-mygovcloud.md), [ADR 0003](0003-claude-on-vertex-tiered-by-job.md), [ADR 0005](0005-rag-never-counts.md)

## Sources

- [Google Cloud data residency](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/data-residency)
- [multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)
- [bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)

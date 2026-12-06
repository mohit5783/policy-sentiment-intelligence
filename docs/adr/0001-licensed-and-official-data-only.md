# ADR 0001: Licensed and official data only

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

PSI reads public reaction only through the Meltwater API and official platform APIs, and takes policy facts only from official sources. It does not scrape. Where no licensed source covers a platform or a language, the gap is stated in every report's coverage and limits box instead of being filled.

## Context

The client is a public body. A figure it quotes must be defensible down to where each mention came from and on what terms it was collected. That makes the data path a design decision, not an implementation detail.

Today the client's reports are produced from Meltwater dashboard searches and exported files, with analysis and writing done outside Meltwater. The client already licenses Meltwater, but not its API. The Meltwater API is a paid add-on priced on export count, mention volume and daily analytics calls, and Meltwater recommends export, not search, for large pulls. Meltwater MCP is available only to an API customer whose package includes it.

PSI also needs data Meltwater does not supply: every comment and reaction on the client's own posts, comments on news channels' videos, extra X depth, and the policy text with its dated changes. Every one of these sources has an official access path.

## Decision

Every source PSI reads is licensed or official, and each has exactly one access path.

| Source | Access path | Cadence |
| --- | --- | --- |
| Meltwater Listening | Meltwater API recurring export, one saved search per watch (`meltwater_search_id`) | Daily |
| Meltwater streaming (Phase 3) | Webhook into the ingest service | Real time, spike alerts only |
| Meltwater MCP (bought, remote) | Saved searches, Boolean query help, mention search, analytics for the watch builder and analyst | On demand |
| Client owned accounts | Meta Graph API, YouTube Data API, X owned reads | Every 6 hours |
| YouTube public | YouTube Data API | Daily |
| X | X API Enterprise, where Meltwater's X coverage is thin | Daily |
| Policy facts | Ministry releases, the programme's official portal, Hansard, Bernama | On change |

Rules that follow from this decision:

1. Collectors are plain code, one per source. No collector reads a source outside this table (FR-5).
2. Bulk pulls use Meltwater export, never repeated search. Streamed mentions feed spike alerts only; report figures come from daily collection.
3. Collectors replace author identifiers with `author_hash` before writing. Everything else in the payload lands unchanged in the write-once raw bucket, so every mention row links back to a licensed payload.
4. Meltwater's Malaysian coverage (Facebook, Instagram and TikTok comment text; Malay, Chinese and Tamil outlets) is confirmed in writing before go-live. Every confirmed gap appears in every coverage and limits box.
5. Retention and reuse follow the Meltwater licence and each platform's terms, with periods set by counsel.
6. The Meltwater API and MCP package is the first Phase 0 procurement item and a tracked risk (R-01). Until it arrives, dashboard file exports may land in the raw bucket within the licence terms, for gold-set building and hand-checked Phase 1 reports only. No daily automation and no watch builder run on that interim path.

## Alternatives considered

### Scraping public pages

Scraping would reach places no licensed path covers, such as comments on pages the client does not own, and it carries no per-export fee.

Rejected. Scraping runs outside both the platforms' API terms and any licence, and whether it is lawful for this use is a question counsel would have to answer platform by platform. A public-sector client cannot defend a figure built on data it had no right to collect, and one challenge would discredit every report, not one. Scrapers also break whenever a page changes, which turns report day into a repair job.

### Dashboard file exports as the main path

The client already produces exports from the Meltwater dashboard, so this path needs no new procurement and removes R-01.

Rejected as the main path. A file export is a manual step each day: labelling cannot run on schedule, and the 10:00 MYT draft depends on a person remembering. A hand-downloaded file reaches the pipeline with no machine record of which saved search, query version and pull produced it, so a snapshot cannot prove the lineage of its mentions without a person vouching for each file. Meltwater MCP needs the API package, so the watch builder would have nothing to call. The path is kept only as the Phase 1 interim described in the Decision, within licence terms.

### Official platform APIs only, without Meltwater

This would remove the Meltwater licence and leave PSI with direct relationships only.

Rejected. The platform APIs in this design cover the client's own accounts, YouTube comments and X. They do not give news coverage across Malay, English, Chinese and Tamil outlets, or public posts across platforms at the breadth a watch needs. PSI would need many more collectors and still have larger gaps.

### A second social-listening vendor alongside Meltwater

A second vendor could cross-check volumes and fill gaps in Meltwater's Malaysian coverage.

Not adopted at launch. It doubles licence cost, adds a second schema mapping and cross-vendor duplicate handling, and its own Malaysian coverage would be just as unconfirmed. It stays a gap-filler option: if the written coverage confirmation in Phase 0 shows gaps the official APIs cannot fill, a second licensed vendor is assessed against those gaps (R-03). It would join as one more collector behind the same normaliser.

## Consequences

Positive:

- Every mention traces to a licensed payload in the raw bucket, which supports FR-16 and NFR-10.
- One saved search per watch makes the Meltwater side of a watch auditable: the editor approves the query, and the export follows it.
- Official APIs for owned accounts, YouTube and X give PSI a partial exit from Meltwater (R-26).
- A new licensed source is one more collector mapped to the same mention schema.

Negative:

- The Meltwater API licence is a cost outside the token figures, driven by export count, mention volume and daily analytics calls (R-27). The licence itself is the same cost a manual team pays.
- Phase 1 cannot run on daily data until the API and MCP package is bought. R-01 has the highest exposure in the register (20 of 25).
- Some reaction is out of reach. Comments on pages the client does not own have no official fallback in this design, so a coverage gap there is accepted and stated, never filled (R-03).
- API terms, access tiers and pricing can change mid-contract (R-05), and licence terms bound how long data is kept (R-14).

## How we will know it is working

| Check | Where it shows | Risk |
| --- | --- | --- |
| Purchase order and API token in hand by the middle of Phase 0; the quote includes MCP and export limits of at least 100,000 mentions a week per watch | Phase 0 gate review | R-01 |
| Written coverage confirmation received; gap list exists before the first report | Phase 0 gate | R-03 |
| Every report's coverage and limits box lists sources, volume per platform and data gaps | Critic and editor review, every report | R-03, R-12 |
| The audit log shows no collector call to a source outside the Decision table | Audit log, monthly review | R-14 |
| Every mention row resolves to a raw payload | Data-model integrity check | NFR-3 |
| Meltwater usage stays inside package limits | Usage tracking against the pricing drivers | R-05, R-27 |
| No data older than its retention period in any store | Retention check at each monthly review | R-14 |

## Related documents

- [PRD](../01-prd.md): FR-5, FR-6, FR-7, NFR-10, D-1, D-2, D-7
- [System design](../02-system-design.md)
- [Data model](../04-data-model.md)
- [MCP tools](../05-mcp-tools.md)
- [Security and threat model](../11-security-and-threat-model.md)
- [Risk register](../risk-register.md): R-01, R-03, R-05, R-14, R-26, R-27
- [Roadmap](../roadmap.md): Phase 0
- [Watch builder agent](../agents/watch-builder.md)
- [Meltwater outage runbook](../runbooks/meltwater-outage.md)
- [ADR 0009: Aggregate-only reporting, enforced in tools](0009-aggregate-only-reporting.md)

## Sources

- Meltwater listening API overview: https://developer.meltwater.com/guides/listening/overview
- Meltwater API pricing basis: https://help.meltwater.com/en/articles/4723223-exporting-your-data-with-the-meltwater-api
- Meltwater MCP guide: https://developer.meltwater.com/guides/meltwater-mcp/overview

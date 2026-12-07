# Runbook: Meltwater outage

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Use this runbook when Meltwater data does not arrive: an export day is missing, the Meltwater API returns errors, or the `meltwater-relay` cannot reach Meltwater MCP. The rule throughout is that a missing day is a stated gap, never a filled one: PSI does not scrape, and does not load data by hand to cover an outage ([ADR 0001](../adr/0001-licensed-and-official-data-only.md)).

## When to use

| Alert or sign | Meaning |
| --- | --- |
| Source missing: Meltwater | A Meltwater export day for a watch has not landed by the 04:00 MYT cut; the platform engineer is alerted, and if the day is still missing at the report-day freeze, the editor is told at once |
| Completeness warning | A Meltwater source-day is below a quarter of its trailing 28-day median |
| Collector errors | `collect-meltwater` failing repeatedly in the daily cycle |
| Relay errors | The watch builder or analyst cannot reach Meltwater MCP through `meltwater-relay` |

## What happens automatically

- The collector retries with exponential backoff three times, then hourly until the report run freezes.
- If the day lands before the 07:00 MYT freeze on report day, nothing else is needed.
- If it has not landed by the freeze, the run continues and the coverage and limits box states the missing day; the figures use only what landed.

## Steps

1. **Find the scope.** In the daily-cycle dashboard, check which watches and which days are missing, and whether other sources (owned accounts, YouTube, X) landed. One watch missing points to its saved search; every watch missing points to Meltwater or the token.
2. **Check credentials and configuration.**
   - Is the Meltwater token valid? It lives in Secret Manager and is read only by `meltwater-relay` and `collect-meltwater`; never copy it anywhere else.
   - Is the watch's recurring export still enabled for its saved search?
3. **Check Meltwater's side.** Contact Meltwater support or the account manager with the saved search ids and the failing times. Keep a note of the reference.
4. **Tell the editor** the expected effect on the next report: which days, which watches, and whether the outage is likely to clear before the freeze.
5. **Let the collector recover.** When the API returns, the collector's hourly retries pull the missed day. If that happens before the freeze, the report is unaffected.
6. **If it does not recover before the freeze**, the report goes ahead with the gap stated. The editor decides whether the gap is large enough to mention in the release note to the client.

## Relay or MCP outage

| Who is affected | Effect | Action |
| --- | --- | --- |
| Analyst | Optional Meltwater search and analytics calls fail; the findings pack is built from the warehouse, which holds the collected data | None for the report; note the outage in the run's log |
| Watch builder | New watch drafts cannot be tested against Meltwater | Hold new drafts until the relay recovers; existing watches are unaffected |
| Phase 3 spike alerts | The streaming webhook receives nothing; editors get no spike alerts | Tell editors that alerts are paused; streamed data never feeds report figures anyway |

## What never to do

- Never scrape a platform or site to replace a missing day.
- Never load a dashboard export file into a live report's data by hand: it carries no machine record of the saved search, query version and pull that produced it, so the snapshot could not prove its lineage.
- Never present figures for a missing day as if they were complete.

## After the outage

- Late-arriving data lands in the warehouse with its true `published_at`. It does not change any approved figure; it appears in later reports' trend series.
- Record the outage, its duration and the reports it affected.
- Repeated or long outages are tracked under [R-07](../risk-register.md); coverage gaps that persist are tracked under [R-03](../risk-register.md).

## Related documents

- [ADR 0001: Licensed and official data only](../adr/0001-licensed-and-official-data-only.md)
- [System design](../02-system-design.md)
- [Architecture](../03-architecture.md)
- [Report day](report-day.md)
- [SLOs and observability](../12-slos-and-observability.md)
- [Risk register](../risk-register.md)

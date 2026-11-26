# Splunk

## Purpose

Splunk is a platform for ingesting, searching, correlating, and reporting on
machine data, including security and operational logs.

## Overview

Security teams use indexed events, SPL searches, scheduled detections, and
dashboards to investigate activity and monitor operational coverage.

## Use cases

- Search and correlate events with the Search Processing Language.
- Build correlation searches and scheduled detections.
- Create incident dashboards and operational reports.
- Normalize and enrich security events.
- Automate response actions with approved SOAR workflows.

## Recommended workflow

1. Record the triggering search or event.
2. Convert relevant entities into case fields.
3. Search direct evidence first.
4. Pivot to identity, endpoint, network, and application sources.
5. Check field availability and indexing delays.
6. Export or link supporting evidence in the incident record.

## Search considerations

- Use a bounded time range and known indexes.
- Normalize timestamps and account for ingestion delay.
- Prefer verified field names over broad string searches.
- Preserve the exact query and result context.
- Test searches in a controlled environment before scheduling them.

## Installation

Use the supported Splunk Enterprise or Splunk Cloud deployment and the
official administrator documentation for installation and data onboarding.
Confirm indexes, source types, timestamp parsing, role permissions, retention,
and ingestion licensing with the platform owner.

## Usage

Search Processing Language (SPL) pipelines begin with a search and pass
results through commands separated by `|`.

| SPL element | Purpose |
|---|---|
| `index=<name>` | Limit search to an approved index. |
| `earliest` / `latest` | Bound the event time range. |
| `stats` | Aggregate events into counts or other measures. |
| `table` | Select fields for a concise result set. |

## Command reference

The SPL elements above are common pipeline components. Search command behavior
and available fields depend on the installed Splunk version and data model.

## Examples

```spl
index=main earliest=-24h
| stats count by sourcetype
| sort - count
```

Replace `main` with an authorized index. The query summarizes event counts by
source type over the last 24 hours; results depend on index access, timestamp
parsing, and ingestion delay.

## Requirements and dependencies

Search completeness depends on licensing, index permissions, event parsing,
retention, and ingestion health. Analysts need access to the relevant indexes
and data models; accelerated searches may require configured data models.

## Limitations and troubleshooting

Broad searches can be expensive; use bounded time ranges and verified fields.
Validate saved searches against representative events before enabling
schedules or response actions. If results are missing, check index access,
time range, sourcetype, and parsing before widening the search.

## Additional resources

- [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual)
- [Splunk Enterprise documentation](https://docs.splunk.com/Documentation/Splunk/latest)

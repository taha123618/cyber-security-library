# Splunk

Splunk is a platform for ingesting, searching, correlating, and reporting on
machine data, including security and operational logs.

## Common SOC uses

- Search and correlate events with the Search Processing Language.
- Build correlation searches and scheduled detections.
- Create incident dashboards and operational reports.
- Normalize and enrich security events.
- Automate response actions with approved SOAR workflows.

## Investigation workflow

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

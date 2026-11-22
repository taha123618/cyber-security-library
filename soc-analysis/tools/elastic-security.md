# Elastic Security

Elastic Security provides SIEM search, detection rules, endpoint telemetry,
and investigation features built around the Elasticsearch ecosystem.

## Common SOC uses

- Search logs with KQL or Elasticsearch Query DSL.
- Build or import detection rules.
- Correlate endpoint, identity, network, and cloud events.
- Group related alerts into cases.
- Use timelines for evidence and event sequencing.
- Hunt across historical security data.

## Investigation workflow

1. Identify the alert rule, severity, entities, and time range.
2. Open the event or timeline and verify source fields.
3. Search for the same account, host, process, file, or address.
4. Expand from one known indicator to adjacent activity.
5. Correlate with endpoint or network telemetry.
6. Record findings and disposition in a case.

## Detection quality

Before enabling or tuning a rule, document:

- expected event source;
- required fields;
- normal and approved behavior;
- likely false-positive patterns;
- severity and response priority;
- tests or sample events;
- owner and review schedule.

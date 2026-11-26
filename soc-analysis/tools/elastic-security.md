# Elastic Security

## Purpose

Elastic Security provides SIEM search, detection rules, endpoint telemetry,
and investigation features built around the Elasticsearch ecosystem.

## Overview

It brings event search, alert triage, timelines, cases, and endpoint response
into a shared Elastic deployment.

## Use cases

- Search logs with KQL or Elasticsearch Query DSL.
- Build or import detection rules.
- Correlate endpoint, identity, network, and cloud events.
- Group related alerts into cases.
- Use timelines for evidence and event sequencing.
- Hunt across historical security data.

## Recommended workflow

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

## Installation

Elastic Security is enabled within a supported Elastic Stack or Elastic Cloud
deployment; it is not installed as a separate analyst CLI. Confirm compatible
versions, ingest pipelines, data views, role-based access, retention, and
license features with the platform owner.

## Usage

Use the Security app to inspect alerts, timelines, cases, and detection rules.
Kibana Query Language (KQL) is commonly used for filtering event fields.

| Query element | Purpose |
|---|---|
| `field: value` | Match a field value. |
| `and`, `or`, `not` | Combine or negate conditions. |
| `*` | Wildcard matching where supported. |

## Command reference

The KQL elements above filter event fields in the current data view. KQL is
not the same language as Elasticsearch Query DSL.

## Examples

```text
event.category: authentication and event.outcome: failure
```

This filters events mapped to ECS authentication failures. Results depend on
the data view, field mappings, and time picker; an empty set is not proof that
the activity did not occur.

## Requirements and dependencies

Reliable detections require consistent ECS field mapping, synchronized
timestamps, complete data sources, and sufficient retention. Required
features and integrations can vary by Elastic subscription and deployment.

## Limitations and troubleshooting

KQL is a filter language, not the full Elasticsearch Query DSL. Rule behavior
can vary by version and licensing. Test rule changes against representative
data and verify alert grouping before enabling them.

## Additional resources

- [Elastic Security documentation](https://www.elastic.co/guide/en/security/current/index.html)
- [Kibana Query Language reference](https://www.elastic.co/guide/en/kibana/current/kuery-query.html)

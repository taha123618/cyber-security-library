# Microsoft Sentinel

## Purpose

Microsoft Sentinel is a cloud-native security information and event management
platform for collecting, correlating, investigating, and responding to events.

## Overview

It integrates cloud and third-party telemetry with analytics rules, incident
investigation, hunting, workbooks, and approved automation.

## Use cases

- Ingest Microsoft 365, Azure, endpoint, network, and third-party logs.
- Run analytics rules and scheduled correlation queries.
- Investigate incidents with entity and timeline views.
- Automate approved response steps through playbooks.
- Hunt with saved and custom Kusto Query Language searches.
- Measure incidents and analyst activity with workbooks.

## Recommended workflow

1. Review the incident, severity, entities, and alert provenance.
2. Open mapped entities and related events.
3. Query identity, endpoint, cloud, email, and network telemetry.
4. Validate the event against account owner and change records.
5. Use a playbook only when the action is authorized and documented.
6. Record evidence, disposition, closure code, and next steps.

## Automation considerations

- Separate recommendation from automatic action.
- Require approval for account disablement or network containment.
- Protect playbook identities and secrets.
- Log every automated decision and action.
- Test playbooks against non-production resources.

## Installation

Microsoft Sentinel is deployed in an Azure Log Analytics workspace; there is
no local package installation for analysts. Confirm the workspace, data
connectors, retention settings, RBAC roles, and licensing or data-ingestion
costs with the platform owner. Use test workspaces for rule and playbook
changes.

## Usage

Run queries in the Logs experience with a bounded time range. Table names and
fields depend on enabled connectors and the workspace schema.

| KQL element | Purpose |
|---|---|
| `where` | Filter rows by time, field value, or condition. |
| `summarize` | Aggregate events into counts or other measures. |
| `project` | Select fields to return. |
| `take` | Limit rows while testing a query. |

## Command reference

These are KQL operators used in the example and common hunting queries. Verify
table and field names against the workspace schema.

## Examples

```kusto
SecurityEvent
| where TimeGenerated > ago(1h)
| summarize EventCount = count() by Computer
| order by EventCount desc
```

This returns event counts by computer for the last hour. It requires the
`SecurityEvent` table and corresponding permissions; an empty result may mean
the connector is not configured rather than that no activity occurred.

## Requirements and dependencies

Sentinel requires an Azure Log Analytics workspace, enabled data connectors,
appropriate Azure RBAC permissions, and retention settings. Query results
depend on the tables and schema populated by those connectors. Playbooks also
require approved automation identities and connector permissions.

## Limitations and troubleshooting

Connector delays, schema changes, workspace permissions, retention, and
ingestion costs affect query results. Validate time zones and event timestamps,
use bounded queries, and test automation against non-production resources.
Review the run history and identity permissions when a playbook fails.

## Additional resources

- [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/)
- [Kusto Query Language reference](https://learn.microsoft.com/azure/data-explorer/kusto/query/)

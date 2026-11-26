# osquery

## Purpose

osquery exposes operating system data through SQL-style queries. It can be
used locally or through a centralized endpoint fleet manager.

## Overview

The agent represents host state as virtual tables, allowing read-only queries
for process, user, package, network, and configuration data.

## Use cases

- Query processes, users, services, startup items, and open sockets.
- Inspect package and software inventory.
- Review listening services and network connections.
- Investigate scheduled tasks or persistence locations.
- Build scheduled endpoint detections.
- Confirm configuration and system changes.

## Query concept

```sql
SELECT name, path, pid, uid
FROM processes;
```

The exact available tables and fields depend on operating system and osquery
version.

## Recommended workflow

1. Validate the endpoint identity and osquery status.
2. Search process, user, network, file, and startup tables.
3. Identify relationships between a process and its parent or socket.
4. Compare the result with a process baseline or software inventory.
5. Preserve query output and collection time.
6. Pivot to broader log sources for external context.

## Deployment considerations

- Use signed configuration and approved query schedules.
- Limit queries that create high disk or CPU load.
- Protect query results because they may contain sensitive system data.
- Centralize logs with access controls and retention rules.

## Installation

Install the supported osquery package for the endpoint operating system, or
deploy it through an approved fleet manager. Validate the package source,
version, configuration signature, query schedule, and result destination.
Central management features may require an additional product or service.

## Usage

The interactive shell can run read-only SQL queries against the local host:

```bash
osqueryi "SELECT name, path, pid, uid FROM processes LIMIT 10;"
```

| Element | Purpose |
|---|---|
| `osqueryi` | Start the interactive local shell or execute a query. |
| `SELECT` | Choose columns from an osquery virtual table. |
| `LIMIT` | Bound returned rows during investigation. |
| `.schema <table>` | Inspect columns available in the installed version. |

## Command reference

The example uses a local interactive query. Check the installed table schema
and required permissions before deploying a query to a managed fleet.

## Examples

The query returns up to ten process names, paths, PIDs, and UIDs on the local
endpoint. Table schemas and columns vary by OS and release; validate a query
on a test host before scheduling it fleet-wide.

## Requirements and dependencies

Table availability depends on the endpoint OS, osquery version, and
permissions. Some tables require elevated privileges. A fleet deployment
also needs a managed configuration, secure result transport, and an approved
query schedule.

## Limitations and troubleshooting

Results reflect collection time and may be incomplete if the agent is
offline or a table is unsupported. Expensive queries can increase endpoint
load. Check the installed table schema and agent status, and apply query
access controls, retention, and privacy review to centralized results.

## Additional resources

- [osquery documentation](https://osquery.readthedocs.io/en/stable/)
- [osquery source repository](https://github.com/osquery/osquery)

# osquery

osquery exposes operating system data through SQL-style queries. It can be
used locally or through a centralized endpoint fleet manager.

## Common SOC uses

- Query processes, users, services, startup items, and open sockets.
- Inspect package and software inventory.
- Review listening services and network connections.
- Investigate scheduled tasks or persistence locations.
- Build scheduled endpoint detections.
- Confirm configuration and system changes.

## Example concept

```sql
SELECT name, path, pid, uid
FROM processes;
```

The exact available tables and fields depend on operating system and osquery
version.

## Investigation workflow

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

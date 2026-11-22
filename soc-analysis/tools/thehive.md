# TheHive

TheHive is an open-source security incident response platform for managing
cases, tasks, evidence, observables, and analyst collaboration.

## Common SOC uses

- Create and assign incidents or investigation cases.
- Record tasks and response timelines.
- Manage indicators and evidence.
- Add enrichment results and analyst notes.
- Track case status and closure reasons.
- Integrate alerts from SIEM, SOAR, or detection tools.

## Case structure

| Item | Purpose |
|---|---|
| Case | Overall incident or investigation |
| Task | Action assigned to an analyst |
| Observable | Indicator, user, host, file, or network entity |
| Timeline | Chronological investigation activity |
| Note | Analyst evidence and interpretation |
| Procedure | Repeatable response action |

## Case workflow

1. Create the case from a confirmed or review-worthy alert.
2. Preserve source alert identifiers and timestamps.
3. Add known affected entities as observables.
4. Assign tasks and due times.
5. Record evidence separately from conclusions.
6. Use a documented closure status.
7. Link detections, incidents, and follow-up actions.

## Quality considerations

- Limit evidence access according to organizational policy.
- Keep sensitive data out of shared fields unless the system is approved.
- Require consistent severity, status, and closure definitions.
- Back up cases and define retention and deletion procedures.

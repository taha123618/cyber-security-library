# TheHive

## Purpose

TheHive is an open-source security incident response platform for managing
cases, tasks, evidence, observables, and analyst collaboration.

## Overview

It organizes investigations into case records and connects analyst work with
alerts, enrichment services, and response integrations.

## Use cases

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

## Recommended workflow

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

## Installation

Use the current StrangeBee deployment documentation for supported
self-managed or hosted editions. Confirm required database, storage,
authentication, mail, backup, and integration settings for the selected
version. Restrict case access and configure retention before importing
production evidence.

## Usage

The standard analyst workflow is through the web interface: create a case,
assign ownership, add observables and tasks, record evidence, then document
disposition. Integrations and API endpoints are version-specific; use the
official API reference rather than copying requests from another deployment.

| Case element | Operational guidance |
|---|---|
| Case | Preserve alert identifiers, severity, owner, and source timestamps. |
| Task | Give each action an owner, status, and due date. |
| Observable | Record type, source, confidence, and handling restrictions. |
| Note or attachment | Separate raw evidence from analyst interpretation. |

## Command reference

There is no universal analyst CLI. Use the API reference for the deployed
version when automating case creation or integration workflows.

## Examples

For a training alert, create a test case, record the alert ID and time range,
add a synthetic host observable, assign a review task, and close the case with
a documented disposition. Do not attach real credentials or unrelated
personal data.

## Requirements and dependencies

The selected edition may require a database, object storage, mail delivery,
TLS, and compatible integrations. Confirm API compatibility and supported
versions before connecting alert sources or automation.

## Limitations and troubleshooting

Feature availability varies by release. Case data can contain sensitive
indicators and personal information; backup, access, export, and deletion
controls are essential. Check integration health and API version when alerts
or observables fail to arrive.

## Additional resources

- [TheHive documentation](https://docs.strangebee.com/)
- [TheHive project](https://github.com/TheHive-Project/TheHive)

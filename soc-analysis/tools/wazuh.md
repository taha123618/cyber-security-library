# Wazuh

## Purpose

Wazuh is an open-source security platform for endpoint monitoring, log
collection, file integrity monitoring, threat detection, and security
configuration assessment.

## Overview

Agents forward endpoint data to manager and indexing services for alerting,
inventory, compliance checks, and dashboard investigation.

## Components

- **Wazuh agents:** collect and forward endpoint telemetry.
- **Wazuh server:** analyzes events and evaluates security rules.
- **Indexing and search:** stores alerts and supports investigation.
- **Wazuh dashboard:** provides alerts, agents, inventory, and compliance views.

## Use cases

- Centralize Windows, Linux, macOS, and cloud logs.
- Detect suspicious authentication and process activity.
- Monitor file and registry integrity.
- Check configuration against security baselines.
- Query endpoint inventory and alert history.
- Integrate findings with broader SIEM or case-management workflows.

## Recommended workflow

1. Confirm the alert rule ID, agent, timestamp, and event details.
2. Identify the affected host and asset owner.
3. Review related Wazuh alerts for the same agent or user.
4. Pivot to process, authentication, file, network, and inventory data.
5. Validate the finding against approved changes and normal behavior.
6. Document the disposition and escalation in the case system.

## Useful areas to review

| Area | Purpose |
|---|---|
| Threats and alerts | Review detections and rule context |
| Agents | Check enrollment, status, and last activity |
| Security configuration assessment | Identify failed configuration checks |
| File integrity monitoring | Investigate unauthorized file changes |
| Vulnerability detection | Prioritize known endpoint weaknesses |
| Inventory | Review hardware, software, ports, users, and processes |

## Deployment considerations

- Protect agent-to-manager communication and dashboard access.
- Enroll agents through an approved deployment process.
- Limit collection to required hosts, logs, and fields.
- Tune noisy rules using asset, process, and change context.
- Define retention, backup, and account-recovery procedures.

> [!IMPORTANT]
> Monitor only authorized endpoints and follow organizational privacy and
> retention requirements.

## Installation

Follow the official installation guide for a supported all-in-one or
distributed deployment. Confirm compatible manager, indexer, dashboard, and
agent versions, TLS, enrollment policy, storage, and retention. Use supported
packages and signed repositories for the endpoint operating system.

## Usage

Review events and agent health in the dashboard. On a self-managed Linux
manager, the following read-only service check can help diagnose availability:

```bash
systemctl status wazuh-manager
```

| Area or command | Purpose |
|---|---|
| Dashboard alert view | Review rule, agent, timestamp, and event fields. |
| Agent status | Check enrollment, connectivity, and last activity. |
| `systemctl status wazuh-manager` | Check whether the manager service is running. |

## Command reference

The service command is a local status check on Linux managers. Dashboard
filters and API details vary by Wazuh release and deployment.

## Examples

Filter the dashboard for an agent and a bounded time interval, open one alert,
and compare its rule ID and raw event with the host's approved change history.
Record the agent version and last check-in when data is missing.

## Requirements and dependencies

The platform needs compatible manager, indexer, dashboard, and agent
versions, plus resources for event indexing and storage. Size the deployment
for endpoint count, retention, and enabled modules.

## Limitations and troubleshooting

Incomplete enrollment, clock drift, unsupported agents, queue pressure, and
noisy rules can affect coverage. Check agent check-in time, manager health,
and indexing status before interpreting gaps. Restrict dashboard/API access
and protect agent keys and event data.

## Additional resources

- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Wazuh source repository](https://github.com/wazuh/wazuh)

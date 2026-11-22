# Wazuh

Wazuh is an open-source security platform for endpoint monitoring, log
collection, file integrity monitoring, threat detection, and security
configuration assessment.

## Components

- **Wazuh agents:** collect and forward endpoint telemetry.
- **Wazuh server:** analyzes events and evaluates security rules.
- **Indexing and search:** stores alerts and supports investigation.
- **Wazuh dashboard:** provides alerts, agents, inventory, and compliance views.

## Common SOC uses

- Centralize Windows, Linux, macOS, and cloud logs.
- Detect suspicious authentication and process activity.
- Monitor file and registry integrity.
- Check configuration against security baselines.
- Query endpoint inventory and alert history.
- Integrate findings with broader SIEM or case-management workflows.

## Investigation workflow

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

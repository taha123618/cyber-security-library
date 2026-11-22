# Microsoft Sentinel

Microsoft Sentinel is a cloud-native security information and event management
platform for collecting, correlating, investigating, and responding to events.

## Common SOC uses

- Ingest Microsoft 365, Azure, endpoint, network, and third-party logs.
- Run analytics rules and scheduled correlation queries.
- Investigate incidents with entity and timeline views.
- Automate approved response steps through playbooks.
- Hunt with saved and custom Kusto Query Language searches.
- Measure incidents and analyst activity with workbooks.

## Investigation workflow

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

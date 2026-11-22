# SOC Incident Response

Incident response coordinates triage, containment, eradication, recovery,
and follow-up after an incident is confirmed or strongly suspected.

## Response phases

1. **Prepare:** maintain contacts, roles, procedures, tools, and logging.
2. **Detect and analyze:** validate scope and establish a timeline.
3. **Contain:** limit further impact while preserving evidence.
4. **Eradicate:** remove malicious persistence or unsafe changes.
5. **Recover:** restore validated systems and monitoring.
6. **Review:** document lessons and improve controls.

## Initial incident record

Capture:

- detection and reporting time;
- affected users, hosts, applications, and regions;
- incident owner and response team;
- current confidence level;
- known attack or event timeline;
- containment decisions;
- evidence locations;
- next planned action.

## Containment considerations

Containment options include account disablement, session revocation, network
isolation, application restriction, and credential reset. Choose actions based
on:

- confirmed scope;
- operational criticality;
- evidence preservation needs;
- business risk;
- authorization and policy;
- likely attacker persistence.

Avoid destructive containment without approval when the action could remove
evidence or interrupt critical services.

## Handoff and communication

Use concise status updates:

- what is confirmed;
- what remains unknown;
- what changed since the previous update;
- what action is underway;
- who owns the next decision;
- when the next update will occur.

## Post-incident work

Create or improve detections, close unnecessary access, update response
runbooks, patch vulnerabilities, tune noisy alerts, and assign ownership to
remediation tasks.

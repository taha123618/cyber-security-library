# SOC Log Analysis

Log analysis uses records from systems and services to reconstruct activity,
validate alerts, and identify suspicious patterns.

## Key log sources

| Source | Typical evidence |
|---|---|
| Identity provider | Sign-in, MFA, password, role, and session events |
| Endpoint | Processes, files, registry, network, and user activity |
| Firewall or proxy | Allowed and denied connections, URLs, and addresses |
| DNS | Requested names and resolver responses |
| Email security | Delivery, attachment, URL, and authentication results |
| Cloud control plane | Administrative actions and configuration changes |
| Application | User actions, API calls, authentication, and audit records |

## Investigation sequence

1. Normalize timestamps and determine the event time zone.
2. Identify the relevant account, host, source address, and time window.
3. Search direct evidence first, then expand to adjacent events.
4. Correlate activity using stable identifiers where possible.
5. Separate facts from analyst interpretation.
6. Preserve queries, filters, and results for later review.

## Pivot checklist

- IP address: connections, authentication, geolocation context, and user activity
- Account: sign-ins, privilege changes, endpoints, and application access
- Host: process activity, network connections, users, and anomalies
- File or hash: execution, origin, access, and prevalence
- Domain or URL: DNS, proxy, email, and endpoint references

## Practical filters

Before filtering, record the query time range and data source. Begin with one
known indicator, add confirmed context, and avoid broad searches that obscure
the relevant event.

```text
account = "approved-test-user"
AND timestamp between "investigation start" and "investigation end"
```

## Quality checks

- Confirm whether the log source was available during the event.
- Check clock synchronization and ingestion delays.
- Verify field meanings because vendor schemas differ.
- Test whether missing data is normal or indicates collection failure.
- Compare against a known approved baseline or change.

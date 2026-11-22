# Suricata

Suricata is an open-source network intrusion detection and prevention system.
It captures traffic, identifies protocols, evaluates signatures, and can
generate network security events.

## Common SOC uses

- Detect malicious traffic patterns and known protocol abuse.
- Inspect application-layer protocol metadata.
- Generate IDS alerts for investigation.
- Capture packet evidence in approved environments.
- Correlate network detections with endpoint and identity telemetry.

## Investigation workflow

1. Review the signature ID, severity, timestamp, source, and destination.
2. Identify the asset role and address ownership.
3. Check alert metadata and protocol context.
4. Validate the flow using packet capture or Zeek records when authorized.
5. Search the same source and destination around the event time.
6. Determine whether the activity is malicious, benign, or inconclusive.

## Deployment considerations

- Enable only network traffic that the organization is authorized to inspect.
- Monitor packet loss and sensor CPU utilization.
- Keep rules and protocol decoders current.
- Separate IDS alerting from blocking until behavior is validated.
- Protect packet captures because they can contain sensitive data.

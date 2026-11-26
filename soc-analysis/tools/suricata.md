# Suricata

## Purpose

Suricata is an open-source network intrusion detection and prevention system.
It captures traffic, identifies protocols, evaluates signatures, and can
generate network security events.

## Overview

It can operate as a network sensor or analyze stored traffic, producing alerts
and structured event logs for investigation.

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

## Installation and setup

Install packages or build instructions from the official Suricata documentation
for the supported Linux or BSD platform. Confirm the capture backend, network
interface, ruleset source, and configuration path for the installed version.
For managed sensors, deploy through the organization's approved configuration
management process.

## Usage

Use the local configuration test before starting or reloading a sensor:

```bash
suricata -T -c /etc/suricata/suricata.yaml
```

| Option | Purpose |
|---|---|
| `-T` | Test configuration and exit. |
| `-c <file>` | Select the configuration file. |
| `--build-info` | Display build features and capture backend information. |

## Command reference

The options above can be combined to validate a specific configuration before
deployment. Check the installed version's help for additional options.

## Examples

The configuration test should report whether the configuration and referenced
rules can be loaded. A successful test does not confirm that the sensor sees
the intended traffic; check interface selection, packet counters, and event
logs separately.

## Requirements and limitations

Live capture usually needs elevated access or the required packet-capture
capabilities. Rule coverage, feed freshness, traffic visibility, and packet
loss affect results. IDS alerts can be false positives; enabling inline
blocking requires a separate change review and rollback plan.

## Additional resources

- [Suricata documentation](https://docs.suricata.io/en/latest/)
- [Suricata source repository](https://github.com/OISF/suricata)

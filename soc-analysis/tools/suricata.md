# Suricata

## Purpose

Suricata is an open-source network intrusion detection and prevention system.
It captures traffic, identifies protocols, evaluates signatures, and can
generate network security events.

## Overview

It can operate as a network sensor or analyze stored traffic, producing alerts
and structured event logs for investigation.

## Use cases

- Detect malicious traffic patterns and known protocol abuse.
- Inspect application-layer protocol metadata.
- Generate IDS alerts for investigation.
- Capture packet evidence in approved environments.
- Correlate network detections with endpoint and identity telemetry.

## Recommended workflow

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

## Installation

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

For offline analysis, process a verified sample capture and direct generated
logs to a separate case directory. Offline PCAP analysis does not require
live-interface capture privileges, but it can still generate sensitive
event data.

| Option | Purpose |
|---|---|
| `-T` | Test configuration and exit. |
| `-c <file>` | Select the configuration file. |
| `--build-info` | Display build features and capture backend information. |
| `-r <file>` | Read a PCAP file for offline analysis. |
| `-l <directory>` | Write logs and outputs to a selected directory. |

## Command reference

The options above can be combined to validate a specific configuration before
deployment. Check the installed version's help for additional options.

## Examples

```bash
mkdir -p ./case-output
suricata -r ./case-copy/sample.pcap \
  -c /etc/suricata/suricata.yaml \
  -l ./case-output
```

This analyzes a local capture copy using the selected configuration and
writes generated logs under `case-output`. Review `eve.json` for structured
events and check `stats.log` or equivalent statistics for packet loss.
Configuration testing with `-T` reports whether configuration and rules
load; neither a successful test nor empty alert output confirms that a live
sensor sees the intended network traffic.

## Requirements and dependencies

Live capture usually needs elevated access or packet-capture capabilities.
The sensor also needs a supported interface, suitable throughput and
storage, and current rules. Validate configuration and rule sources before
deploying updates.

## Limitations and troubleshooting

Rule coverage, feed freshness, traffic visibility, and packet loss affect
results. IDS alerts can be false positives; enabling inline blocking requires
a separate change review and rollback plan. Check capture statistics and
rule-load errors before concluding that no alerts means no activity.

## Additional resources

- [Suricata documentation](https://docs.suricata.io/en/latest/)
- [Suricata source repository](https://github.com/OISF/suricata)

# Falco

## Purpose

Falco is a runtime threat-detection system that observes system and container
activity and evaluates it against rules.

## Overview

Falco evaluates runtime events from a host or container environment against
rules. Detection visibility depends on the selected driver or eBPF backend,
kernel, runtime, and rule configuration.

## Use cases

- Alert on suspicious behavior in hosts and Kubernetes workloads.
- Develop and test runtime detection rules.
- Investigate runtime alerts with supporting telemetry.

## Installation

Install from the official Falco packages or the supported Helm chart for
Kubernetes. Confirm host kernel, eBPF or driver support, and runtime
compatibility for the target operating system. Start in a test environment;
review rules and alert routing before enabling production monitoring.

For installation and upgrade steps, use the [official platform-specific
guide](https://falco.org/docs/setup/).

## Usage

Falco evaluates runtime events using configured rules and outputs alerts to
configured channels. Check the installed CLI and configuration options
before deploying or changing a sensor:

```bash
falco --help
```

## Command reference

| Command or setting | Purpose |
|---|---|
| `falco --help` | Show CLI options for the installed build. |
| `-c <file>` | Select the Falco configuration file. |
| `rules_files` | Configure rule files loaded by the sensor. |
| `json_output` | Enable structured JSON output where supported. |

## Examples

```bash
falco --help
```

Review the available CLI options for the installed build before starting a
sensor. In a lab, load a reviewed rule set and generate a benign test event
using Falco's documented test procedure; confirm the alert arrives at the
intended output without enabling unreviewed rules.

## Recommended workflow

1. Choose a supported driver or eBPF backend for the host kernel and container runtime, then validate it in a test cluster.
2. Load a reviewed rule set and route alerts to a test destination before enabling production coverage.
3. Generate documented benign test events and confirm expected alerts, timestamps, and host/container identity.
4. Tune noisy rules with detection owners, monitor event drops and resource use, and roll out configuration changes gradually.

## Requirements and dependencies

Host deployment needs a supported Linux kernel and a compatible driver or
eBPF backend. Kubernetes deployment requires the chart's documented
permissions and a supported runtime. Sensor access should be limited to
platform administrators.

## Limitations and troubleshooting

Rule quality and sensor visibility depend on the driver/backend, kernel,
runtime, and rule versions. High event volume can affect resource use or
overwhelm alert destinations. Tune with representative workloads and confirm
event-source health; do not broaden privileges as a troubleshooting shortcut.

## Additional resources

- [Falco documentation](https://falco.org/docs/)

## Safety and operations

Tune rules against representative workloads and monitor for missed or noisy
alerts. Protect event data according to organizational policy.

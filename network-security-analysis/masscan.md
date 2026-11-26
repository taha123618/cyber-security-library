# Masscan

## Purpose

Masscan performs high-speed TCP port discovery across approved address ranges.
Its performance and packet rates make careful scope and rate configuration
essential.

## Overview

Masscan uses a high-speed asynchronous engine that can transmit packets much
faster than conventional connect-based scanners. Rate, interface, routing,
and scope must be intentionally configured to avoid network impact.

## Use cases

- Measure exposed services across an organization's approved address space.
- Compare authorized exposure inventories over time.
- Validate firewall policy in a controlled assessment window.

## Installation

Masscan is available as source and in some Linux distribution repositories.
On Debian-derived distributions:

```bash
sudo apt install masscan
```

Other Linux distributions, macOS, and Windows users should use the upstream
build or release instructions. Verify raw-packet support and interface
selection in the intended environment. Installations can require elevated
network privileges; do not run as root except where the platform requires it.

## Usage

Masscan sends crafted packets and can generate significant traffic. Confirm
written scope, egress path, rate ceiling, monitoring, and stop conditions
before any non-local test. Inspect help first:

```bash
masscan --help
```

## Command reference

| Option | Purpose |
|---|---|
| `-p <ports>` | Select TCP ports to check. |
| `--rate <n>` | Set the packet transmission rate. Start low and use only a reviewed ceiling. |
| `-oL <file>` | Write list-format results to a file. |
| `--interface <name>` | Select the approved network interface. |
| `--echo` | Print configuration and exit without sending scan packets. |

## Examples

```bash
masscan 127.0.0.1 -p80 --rate 10 -oL localhost-ports.txt
```

This bounded example checks one TCP port on the local loopback address at a
low rate and saves list-format output. For any non-local destination, use an
approved written scope and network-owner-approved packet rate.

## Recommended workflow

1. Confirm every included address is owned or explicitly authorized and exclude all out-of-scope ranges.
2. Agree on a conservative rate, scan window, and emergency stop contact with network operations.
3. Validate a small approved scope first, then compare discoveries with the asset inventory.
4. Reconcile results with service owners and retain only the necessary scan evidence; do not treat discovery as vulnerability confirmation.

## Requirements and dependencies

Requires a compatible raw-packet networking stack and often elevated
privileges. Driver behavior and routing differ by operating system. Confirm
the selected interface and egress route before using the tool.

## Limitations and troubleshooting

High packet rates can disrupt systems or network links; use explicit rate
limits and coordinate with monitoring teams. Results may miss filtered or
rate-limited ports and do not identify application vulnerabilities. If
coverage is unexpected, confirm route and interface configuration without
increasing rate or broadening targets.

## Additional resources

- [Masscan repository](https://github.com/robertdavidgraham/masscan)

## Safety

Do not scan public or third-party ranges without written authorization.
High-rate traffic can disrupt services and trigger upstream abuse controls.

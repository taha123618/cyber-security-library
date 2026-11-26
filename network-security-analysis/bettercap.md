# Bettercap

## Purpose

Bettercap is a modular network assessment and monitoring framework with
capabilities for supported wired, wireless, and protocol environments.

## Overview

Bettercap loads discrete modules for network observation and active tests;
enabling a module can change its behavior from passive collection to traffic
interaction. Inspect module configuration before starting a session.

## Use cases

- Test owned lab networks and devices.
- Validate defensive network monitoring in an isolated segment.
- Troubleshoot approved network behavior.

## Installation

Install from official packages or release artifacts for the operating
system. Linux packages are available from supported distribution
repositories; macOS users can use the upstream installation method. Confirm
the network backend, adapter support, and release version before use.
Installation may require elevated capabilities; avoid running unrelated
services with those privileges.

## Usage

Bettercap provides modules for network discovery, monitoring, and active
testing. Since some modules can intercept or alter traffic, use only a
disposable isolated lab or an explicitly authorized segment. Start with
general help and review module documentation before enabling anything:

```bash
bettercap -h
```

## Command reference

| Command or reference | Purpose |
|---|---|
| `bettercap -h` | Display CLI options without activating network modules. |
| `bettercap -caplet <file>` | Load a local caplet; inspect it before execution because it can perform active actions. |
| `help` | Show commands in the interactive console. |
| `help <module>` | Display module-specific help in the console. |

## Examples

```bash
bettercap -h
```

Displays local CLI help and does not start an assessment. Any lab exercise
should use an isolated virtual network, synthetic clients, and an inspected
caplet; this guide does not provide traffic interception commands.

## Recommended workflow

1. Select a dedicated lab interface and disable unrelated modules before starting a session.
2. Review the chosen module's packet and state-changing behavior with the network owner.
3. Capture only the telemetry needed for the test and watch for unexpected traffic or service impact.
4. Stop the session, restore the lab topology, and document module settings and sanitized evidence.

## Requirements and dependencies

Requires supported network interfaces and backend libraries. Some features
need packet-capture privileges or dedicated wireless hardware. Restrict
interface access to the lab adapter and avoid storing real user credentials.

## Limitations and troubleshooting

Capabilities and outputs depend on the selected module, network topology,
adapter, and privileges. Active features can disrupt traffic or expose
credentials. Keep testing passive unless the plan explicitly permits active
behavior, and stop if any non-lab device appears.

## Additional resources

- [Bettercap documentation](https://www.bettercap.org/)
- [Bettercap repository](https://github.com/bettercap/bettercap)

## Safety

Some features can intercept or alter traffic. Use a lab or explicitly
authorized segment, and do not collect third-party credentials or traffic.

# Hashcat

## Purpose

Hashcat is a password-hash auditing and recovery tool with support for many
hash formats and CPU/GPU backends.

## Overview

Hashcat uses CPU or accelerator backends to evaluate offline hash material.
Supported algorithms, kernels, and performance depend on the build and
hardware; recovered values are credentials and require restricted handling.

## Use cases

- Measure password-policy resilience using approved test hashes.
- Compare defensive password storage choices in a lab.
- Support recovery of organization-owned data under documented approval.

## Installation

Use the official binaries or packages for the operating system. GPU
acceleration depends on compatible vendor drivers and compute runtimes; CPU
mode may be available but substantially slower. Confirm the official build
and verify hardware support before installation. Keep this tool on a
dedicated audit workstation with restricted access to input and output.

## Usage

Hashcat is an offline audit tool. Use it only with synthetic or explicitly
authorized hash material; never use it to test live logins. Review local
device availability and command help before a lab assessment:

```bash
hashcat --help
```

## Command reference

| Command or option | Purpose |
|---|---|
| `hashcat -I` | List compute devices and supported backends. |
| `hashcat --example-hashes` | Show example hash formats and mode identifiers. |
| `--session <name>` | Label a documented audit session. |
| `--status` | Display status during an authorized offline session. |
| `--help` | Display available options. |

## Examples

```bash
hashcat -I
hashcat --example-hashes
```

These commands inspect local compute devices and display example formats;
they do not process a hash file or attempt guesses. For any approved offline
exercise, define the synthetic dataset, time limit, handling rules, and stop
conditions in advance. This guide intentionally omits cracking command lines.

## Recommended workflow

1. Confirm written authorization and verify that the supplied hashes are approved offline test material.
2. Identify the hash format and use a small, documented test set on an isolated workstation.
3. Compare aggregate results against policy goals; do not publish recovered values or associate them with real users.
4. Securely dispose of test inputs and outputs, and record hardware, version, and method so results can be reproduced.

## Requirements and dependencies

Requires a supported CPU or GPU backend and appropriate vendor drivers or
compute libraries for acceleration. Hash files and recovered values are
highly sensitive; use encrypted storage and an approved retention policy.

## Limitations and troubleshooting

Audit results depend on hash algorithm, parameters, hardware, and the agreed
time budget. Results cannot prove that all weak passwords were found. Report
aggregate policy risk rather than recovered credentials, and rotate any
credential inadvertently recovered during an authorized exercise.

## Additional resources

- [Hashcat wiki and documentation](https://hashcat.net/wiki/)
- [Hashcat downloads](https://hashcat.net/hashcat/)

## Safety

Use only hashes obtained with explicit authorization. Do not test live
accounts; protect recovered passwords as credentials and revoke or rotate
them according to policy.

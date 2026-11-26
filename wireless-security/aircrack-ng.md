# Aircrack-ng

## Purpose

Aircrack-ng is a wireless network security assessment suite with tools for
adapter diagnostics, capture analysis, and authorized configuration testing.

## Overview

Aircrack-ng consists of separate tools for adapter diagnostics, capture,
and offline analysis. Hardware and driver support determine which functions
are available on a given operating system.

## Use cases

- Assess owned wireless equipment in an isolated lab.
- Review authorized captures and validate defensive configuration.
- Troubleshoot supported wireless adapters.

## Installation

Install from official packages for the operating system. On Debian-derived
Linux distributions:

```bash
sudo apt install aircrack-ng
```

On macOS, use the upstream Homebrew or source instructions if the required
wireless features are supported. Windows support is limited by adapter and
driver capability; check the official platform guide before choosing
hardware. Follow local radio and privacy regulations.

## Usage

The suite contains multiple utilities for adapter diagnostics and capture
analysis. Use help or inspect a synthetic capture in an isolated lab; this
guide does not include wireless credential-cracking instructions:

```bash
aircrack-ng --help
```

## Command reference

| Utility or option | Purpose |
|---|---|
| `aircrack-ng --help` | Show capture-analysis options. |
| `airmon-ng --help` | Show adapter-management options. |
| `aircrack-ng -S` | Run a local performance benchmark; it does not process a capture. |
| `airodump-ng --help` | Show capture utility options without starting capture. |

## Examples

```bash
aircrack-ng -S
```

Runs a local performance benchmark and does not capture nearby networks or
process a handshake. For defensive training, use an approved synthetic
capture and document its source, adapter, and analysis version.

## Recommended workflow

1. Define the approved wireless test objective and isolate the lab AP and client devices.
2. Verify adapter, driver, channel, and capture integrity before interpreting any results.
3. Use supplied lab captures to assess configuration and document limitations without targeting nearby networks.
4. Share aggregate recommendations with the network owner, securely remove captures, and verify changes in the lab.

## Requirements and dependencies

Capture and adapter tools require compatible wireless hardware, drivers, and
often elevated device access. Compute benchmarks need no radio adapter.
Confirm hardware feature support and radio-frequency regulations before
deployment.

## Limitations and troubleshooting

Coverage varies by adapter chipset, driver, supported mode, and channel
conditions. Results can include unrelated traffic; avoid capture outside the
lab. Cryptographic protocol changes and incomplete captures affect what can
be concluded. Do not move to adjacent channels or networks to troubleshoot.

## Additional resources

- [Aircrack-ng documentation](https://www.aircrack-ng.org/documentation.html)
- [Linux command reference](../Linux.md)

## Safety

Do not disrupt client connectivity or capture third-party traffic. Perform
active testing only against networks for which written authorization exists.

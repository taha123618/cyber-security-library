# Wifite

## Purpose

Wifite automates selected wireless security assessment checks by orchestrating
supported wireless utilities.

## Overview

Wifite orchestrates other wireless tools and depends on their versions,
adapter capabilities, and driver behavior. Its automation can perform
actions that are not enabled by a passive monitor alone.

## Use cases

- Validate owned wireless equipment in an isolated lab.
- Support a documented assessment of an explicitly authorized test network.

## Installation

Install Wifite from a trusted distribution package or the official source
repository. It depends on other wireless utilities and supported wireless
hardware; review those dependencies for the chosen OS. Use a dedicated,
isolated test VM and verify that the adapter is assigned only to the lab.

## Usage

Wifite automates wireless assessment and can perform active operations. Use
only an isolated lab with a network you own and have written approval to
test. Start with local help; do not run automatic targeting options on shared
or public wireless networks:

```bash
wifite --help
```

## Command reference

| Reference | Purpose |
|---|---|
| `wifite --help` | Display supported options without starting a wireless assessment. |
| Adapter documentation | Confirm supported chipset, driver, and lab mode. |
| Assessment plan | Define the test network, channel, time window, and stop condition. |

## Examples

```bash
wifite --help
```

Displays local options and exits without starting a capture or test. For
defensive control validation, prefer a vendor-supported simulation or a
carefully designed shielded lab, then verify alerts and remediation without
capturing real credentials.

## Recommended workflow

1. Obtain network-owner approval and identify the lab radios and channels.
2. Begin with passive observation; use active checks only when specifically approved.
3. Record adapter, driver, location, time, and test configuration.
4. Protect captures and stop immediately if unrelated users or networks are observed.

## Requirements and dependencies

Requires Linux, supported wireless adapter/driver combinations, and
dependent utilities installed for the selected features. Some operations
require elevated radio-device access. Confirm local spectrum rules and
privacy requirements.

## Limitations and troubleshooting

Automation can transmit frames, interrupt connectivity, or collect
third-party traffic if misconfigured. Hardware and drivers limit results.
Stop if any unrelated network or client appears; do not increase activity or
expand channels as a troubleshooting shortcut.

## Additional resources

- [Wifite repository](https://github.com/kimocoder/wifite2)
- [Linux command reference](../Linux.md)

## Safety

Automation may perform disruptive actions. Never target public or third-party
wireless networks; use a shielded or isolated lab with written authorization.

# Kismet

## Purpose

Kismet is a wireless network detector, sensor, and packet-capture platform
with support for multiple radio technologies and data sources.

## Overview

Kismet receives data from configured wireless sensors and presents device,
packet, and alert metadata through its server and web UI. Data sources and
driver support determine sensor visibility.

## Use cases

- Maintain an authorized wireless asset inventory.
- Monitor approved premises for unexpected wireless activity.
- Collect and review permitted wireless telemetry.

## Installation

Install Kismet using the official packages for the selected operating
system. Linux sensor deployments require supported capture sources and
drivers; macOS and Windows support varies by hardware and release. Follow the
official package repository or build instructions, then configure the web
interface with authentication and TLS before exposing it beyond localhost.

## Usage

Use the web interface to manage data sources, review devices and alerts, and
export approved capture data. Configure only authorized radios and networks.
Confirm the interface, channel plan, and capture mode before enabling a
sensor.

## Command reference

| UI area | Purpose |
|---|---|
| Devices | Review observed wireless devices. |
| Packets and alerts | Examine capture metadata and detection events. |
| Data sources | Confirm the selected interface and sensor configuration. |
| System status | Review sensor health and packet-source status. |
| Logs and exports | Manage local logs and case-approved exports. |

## Examples

In a shielded lab, configure a passive source using a lab adapter, then review
the device list and sensor status in the UI. Verify the capture timestamp and
interface metadata before using or exporting the records. Do not probe or
capture nearby third-party networks.

## Recommended workflow

1. Confirm adapter and regulatory domain support, then use a dedicated monitor interface approved for the site.
2. Configure only the channels and capture duration needed for the authorized survey.
3. Label observations with location and time while minimizing collection of unrelated device identifiers.
4. Review coverage and sensor health, secure captures, and delete or aggregate personal identifiers per policy.

## Requirements and dependencies

Requires a supported Kismet server, compatible radio or other approved data
source, and the required driver/capture permissions. Browser access should be
limited to authorized analysts; secure the web interface and database.

## Limitations and troubleshooting

Coverage depends on radio hardware, driver, source configuration, and
location. Sensor logs can contain persistent device identifiers and personal
data. Limit retention and access, and do not increase capture scope to
troubleshoot missing observations.

## Additional resources

- [Kismet documentation](https://www.kismetwireless.net/docs/)
- [Kismet downloads](https://www.kismetwireless.net/downloads/)

## Safety and data handling

Wireless captures may contain personal or sensitive traffic. Minimize
collection, secure sensor interfaces, and apply retention limits.

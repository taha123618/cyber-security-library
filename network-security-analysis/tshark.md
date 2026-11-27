# TShark

## Purpose

TShark is Wireshark's command-line network protocol analyzer. It can read
capture files, capture traffic through supported interfaces, apply capture
and display filters, and export selected fields.

## Overview

TShark uses Wireshark's protocol dissectors and filter syntax in a
script-friendly CLI. It can analyze saved captures without live capture
privileges, or capture directly where a supported backend is configured.

## Use cases

- Perform command-line packet review during incident response.
- Capture authorized traffic for analysis in Wireshark.
- Extract protocol metadata from a packet capture.

## Installation

Install TShark from the Wireshark package for the OS. On Debian-derived Linux
distributions the package is commonly named `tshark`:

```bash
sudo apt install tshark
```

macOS and Windows installers are available through the official Wireshark
download page. Linux capture permissions and Windows Npcap setup vary by
platform; offline analysis of an existing capture usually does not require
live-capture privileges.

## Usage

List interfaces, then read an approved local capture or use a short,
filtered capture on an authorized interface:

```bash
tshark -D
```

## Command reference

| Option | Purpose |
|---|---|
| `-D` | List capture interfaces. |
| `-i <interface>` | Capture from an interface. |
| `-r <file>` | Read a saved capture. |
| `-f <filter>` | Apply a capture filter while collecting packets. |
| `-Y <filter>` | Apply a display filter. |
| `-T fields -e <field>` | Export selected fields. |
| `-c <count>` | Stop after a bounded packet count. |
| `-w <file>` | Write captured packets to a capture file. |
| `-V` | Print detailed protocol dissection. |

## Examples

```bash
tshark -r ./case-copy/sample.pcap -Y 'dns' -T fields -e frame.time -e dns.qry.name
```

Reads a local capture copy and prints timestamps and DNS query names for
packets matching the display filter. Confirm the capture hash and protect
output because it may reveal internal hostnames.

To capture a bounded set of packets from an authorized interface:

```bash
tshark -i 1 -f 'port 53' -c 100 -w ./case-copy/dns-sample.pcapng
```

First use `tshark -D` to confirm that interface index `1` is the approved
capture interface; substitute the appropriate index if needed. Here `-f` is
a capture filter, so nonmatching packets are not saved.
`-Y` is a display filter applied during analysis and does not limit what a
live capture records. Check the filter syntax for the intended operation.

## Recommended workflow

1. Decide whether the task needs live capture or offline analysis of an existing capture.
2. For live capture, confirm interface, filter, duration, and approved storage before collection.
3. Use display filters and selected fields to keep analysis reproducible; record the TShark and Wireshark versions.
4. Save derived output separately from the original capture and validate conclusions in a packet-aware GUI when useful. Record the capture point and filter because they affect which packets are visible.

## Requirements and dependencies

Offline capture analysis requires read access to the file. Live capture needs
a supported capture backend and interface permissions, which may require
administrator access. Use least privilege and adequate storage for capture
files.

## Limitations and troubleshooting

Visibility depends on capture point, packet loss, encryption, and capture
filters. Display filters do not prevent packets from being captured. Confirm
that filter type and field names match the intended operation; do not widen
the capture to unrelated traffic to find missing events.

## Additional resources

- [TShark manual page](https://www.wireshark.org/docs/man-pages/tshark.html)
- [Wireshark guide in this repository](wireshark.md)

## Safety and data handling

Capture only authorized interfaces and traffic. Packet captures can contain
credentials and personal data; protect, minimize, and retain them according to
policy.

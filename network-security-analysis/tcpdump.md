# tcpdump

## Purpose

tcpdump is a command-line packet capture utility. It supports interface
selection, capture filters, timestamps, and writing or reading packet capture
files.

## Overview

tcpdump captures raw packets at a selected interface and can write them to
PCAP for later analysis. Capture filters reduce what is collected; they do
not decrypt encrypted application payloads.

## Use cases

- Troubleshoot network connectivity and protocol behavior.
- Collect a short, focused capture for an incident investigation.
- Provide packet evidence for review in Wireshark or TShark.

## Installation

On Debian-derived Linux distributions:

```bash
sudo apt install tcpdump
```

On macOS, install through Homebrew; Windows users need a compatible packet
capture backend such as Npcap and should follow the official platform guide.
Capture typically requires elevated privileges or a capture group; grant
only the access needed.



## Usage

List interfaces first, then capture only a short, approved local test:

```bash
tcpdump -D
```

## Command reference

| Option | Purpose |
|---|---|
| `-D` | List available capture interfaces. |
| `-i <interface>` | Select an interface. |
| `-c <count>` | Stop after a bounded number of packets. |
| `-nn` | Avoid name and service resolution. |
| `-w <file>` | Write captured packets to a PCAP file. |
| `-r <file>` | Read an existing capture file. |
| `-s <bytes>` | Limit packet snap length where appropriate. |

## Examples

```bash
tcpdump -i lo -nn -c 10
```

Captures up to ten packets on the local loopback interface without resolving
addresses or service names. Interface names differ by OS. Use a capture
filter to further narrow any approved collection and secure any PCAP output.

## Recommended workflow

1. Confirm the authorized interface, network, filter, and capture window.
2. Use the narrowest collection scope that answers the question.
3. Record timestamps, interface, tool version, and capture settings.
4. Protect captures and analyze them on an approved workstation.

## Requirements and dependencies

Requires libpcap or a compatible platform capture backend and read access to
the selected interface. Linux commonly uses capabilities or a capture group;
macOS and Windows permissions differ. Captures need sufficient local storage.

## Limitations and troubleshooting

Visibility is limited by interface placement, switching, encryption, packet
loss, and capture filters. Snap length and ring-buffer settings can omit
needed data or consume disk. Verify the selected interface and narrow filter;
do not expand collection to unrelated segments when troubleshooting.

## Additional resources

- [tcpdump manual page](https://www.tcpdump.org/manpages/tcpdump.1.html)

## Safety and data handling

Capture only approved traffic and narrow the capture scope. PCAP files may
contain authentication data, personal information, or confidential
communications.

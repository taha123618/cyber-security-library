# Wireshark: Packet Analysis Guide

Wireshark is a graphical and command-assisted network protocol analyzer used
to capture and inspect packets. It supports live capture, offline `.pcapng`
analysis, protocol dissection, filtering, flow inspection, and export to
other tools.

> [!IMPORTANT]
> Capture only traffic you are authorized to inspect. Packet captures may
> contain passwords, tokens, private communication, or confidential data.
> Restrict capture scope and protect capture files as sensitive evidence.

## Table of contents

1. [Installation](#1-installation)
2. [Capture basics](#2-capture-basics)
3. [Capture filters](#3-capture-filters)
4. [Display filters](#4-display-filters)
5. [Inspecting packets](#5-inspecting-packets)
6. [Follow a network stream](#6-follow-a-network-stream)
7. [TLS inspection](#7-tls-inspection)
8. [Protocol analysis](#8-protocol-analysis)
9. [Statistics and expert analysis](#9-statistics-and-expert-analysis)
10. [Export and automation](#10-export-and-automation)
11. [Troubleshooting workflow](#11-troubleshooting-workflow)

---

## 1. Installation

### Linux

Debian or Ubuntu:

```bash
sudo apt update
sudo apt install wireshark tshark
```

During installation, allow non-root capture only if organization policy
permits it.

### macOS

```bash
brew install --cask wireshark
```

The `wireshark` cask installs the Wireshark application; `tshark` is included
in its application bundle rather than being a separate Homebrew formula.
Check whether the command is on your `PATH`:

```bash
command -v tshark
tshark --version
```

If `tshark` is not found, run it directly from the default application
location:

```bash
/Applications/Wireshark.app/Contents/MacOS/tshark --version
```

You can optionally add that directory to your shell's `PATH`. Packet capture
may also require the ChmodBPF component. Follow the official macOS installer
instructions or install the ChmodBPF package included with the official
Wireshark disk image.

### Windows

Install Wireshark with Npcap. Select a capture backend only if the system
administrator approves packet collection.

---

## 2. Capture basics

### Start a capture

1. Open **Capture > Interfaces**.
2. Select the correct physical, Wi-Fi, VPN, or virtual interface.
3. Choose **Start**.
4. Reproduce the issue.
5. Stop the capture promptly.

Before capture, select the smallest available interface and traffic scope.
Avoid capturing other users or unrelated sensitive traffic.

### Identify interfaces

The graphical interface shows available interfaces. The command-line interface
can list them:

```bash
tshark -D
```

Start a short capture on a named interface:

```bash
sudo tshark -i eth0 -a duration:60 -w authorized-capture.pcapng
```

This captures for 60 seconds and writes to `authorized-capture.pcapng`.

### Ring buffers

For long monitoring with limited disk usage:

```bash
sudo tshark -i eth0 \
  -b duration:300 \
  -b files:12 \
  -w authorized-capture.pcapng
```

Ring buffers require disk limits and retention approval. Delete captures
according to the incident or organizational retention policy.

---

## 3. Capture filters

Capture filters use Berkeley Packet Filter (BPF) syntax. They are applied
before packets are stored, improving privacy and disk efficiency.

### Host traffic

```text
host 192.0.2.10
```

Command line:

```bash
sudo tshark -i eth0 -f "host 192.0.2.10" -w host-capture.pcapng
```

### Port traffic

```text
tcp port 443
udp port 53
```

### IP address range

```text
net 192.0.2.0/24
```

### Combine conditions

```text
host 192.0.2.10 and tcp port 443
not arp
tcp or udp
```

Capture filters cannot inspect application protocol fields. Use display
filters for protocol details after capture.

---

## 4. Display filters

Display filters select packets already stored in Wireshark. They do not remove
packets from the capture file.

### IP and network filters

```text
ip.addr == 192.0.2.10
ip.src == 192.0.2.10
ip.dst == 192.0.2.20
ipv6.addr == 2001:db8::10
```

### MAC and protocol filters

```text
eth.addr == 00:11:22:33:44:55
arp
icmp
icmpv6
tcp
udp
```

### Ports and TCP state

```text
tcp.port == 443
tcp.dstport == 80
tcp.flags.syn == 1
tcp.flags.reset == 1
tcp.stream == 3
```

### HTTP

```text
http
http.request
http.response
http.request.method == "POST"
http.host contains "example.com"
http.response.code >= 400
http.request.uri contains "/api/"
```

### DNS

```text
dns
dns.flags.response == 0
dns.flags.response == 1
dns.qry.name contains "example"
dns.a
dns.aaaa
dns.response_to
```

### TLS

```text
tls
tls.handshake
tls.handshake.type == 1
tls.alert_message
tls.record.version
tls.handshake.extensions_server_name contains "example"
```

### Combine expressions

```text
ip.addr == 192.0.2.10 and tcp.port == 443
(tcp.flags.syn == 1 or tcp.flags.reset == 1) and ip.addr == 192.0.2.10
http.request or dns
!(arp or icmp)
```

Display-filter syntax is case-sensitive for field names and uses `==`, `!=`,
`contains`, `&&`, `||`, and `!` in the appropriate format.

---

## 5. Inspecting packets

### Packet list

The packet list shows:

- frame number;
- timestamp;
- source and destination;
- protocol;
- length;
- protocol summary.

### Packet details

Expand protocol fields in the details pane to inspect:

- Ethernet or Wi-Fi headers;
- IPv4 or IPv6 headers;
- TCP or UDP headers;
- application-layer protocol fields;
- dissection errors;
- checksums.

### Packet bytes

The bytes pane shows raw frame data and highlights the bytes corresponding to
the field selected in the packet-details pane.

### Mark and compare packets

Use packet marks to identify evidence. Add a column or note where needed, but
preserve the original packet file as the primary evidence copy.

Useful columns include:

- source and destination port;
- HTTP host;
- DNS query name;
- TLS Server Name Indication;
- TCP stream index;
- response time;
- RTT.

---

## 6. Follow a network stream

Right-click a packet and choose:

- **Follow > TCP Stream**
- **Follow > UDP Stream**
- **Follow > TLS Stream**
- **Follow > HTTP Stream**

Stream following reconstructs application conversation in one direction or
both directions. It may reveal:

- cleartext credentials;
- session tokens;
- API payloads;
- private URLs;
- binary protocols;
- file content.

Do not copy or redistribute sensitive payloads. Redact data in reports and
capture files if policy requires it.

In `tshark`, identify a stream by filter and export relevant fields:

```bash
tshark -r authorized-capture.pcapng \
  -Y "tcp.stream == 3" \
  -x
```

---

## 7. TLS inspection

Without the session key or certificate private key, Wireshark normally shows
TLS encrypted payloads but cannot reveal application-layer HTTP content.

### Decrypt a TLS session with a key log

Configure a browser or application that supports TLS key logging:

```bash
export SSLKEYLOGFILE=/secure/path/sslkeys.log
```

In Wireshark:

1. Open **Preferences**.
2. Select **Protocols > TLS**.
3. Set **(Pre)-Master-Secret log filename**.
4. Reload or capture traffic.

Do not install key logging without application-owner approval. TLS secrets and
session keys are highly sensitive.

### Common TLS issues

Use filters for:

```text
tls.alert_message
tcp.analysis.retransmission
tcp.analysis.lost_segment
tcp.analysis.keep_alive
```

TLS problems may be confused with network problems. Compare the TCP handshake,
certificate exchange, and application response.

---

## 8. Protocol analysis

### HTTP

Helpful fields include:

```text
http.request.method
http.request.uri
http.host
http.response.code
http.content_length
http.content_type
http.location
http.server
```

Extract HTTP requests:

```bash
tshark -r authorized-capture.pcapng \
  -Y "http.request" \
  -T fields \
  -e frame.time \
  -e ip.src \
  -e http.request.method \
  -e http.host \
  -e http.request.uri
```

### DNS

```text
dns.qry.name
dns.a
dns.aaaa
dns.cname
dns.resp.name
dns.flags.rcode
```

Extract DNS queries:

```bash
tshark -r authorized-capture.pcapng \
  -Y "dns.flags.response == 0" \
  -T fields \
  -e frame.time \
  -e ip.src \
  -e dns.qry.name
```

### TCP

Useful TCP analysis filters:

```text
tcp.analysis.retransmission
tcp.analysis.fast_retransmission
tcp.analysis.out_of_order
tcp.analysis.lost_segment
tcp.analysis.duplicate_ack
tcp.analysis.zero_window
tcp.analysis.window_full
tcp.analysis.rto
tcp.time_delta
tcp.window_size_value
```

### ICMP

```text
icmp.type
icmp.code
icmpv6.type
```

ICMP analysis can reveal unreachable networks, blocked paths, fragmentation,
and MTU problems.

---

## 9. Statistics and expert analysis

### Wireshark menu tools

- **Statistics > Protocol Hierarchy**
- **Statistics > Conversations**
- **Statistics > Endpoints**
- **Statistics > IPv4 Statistics**
- **Statistics > I/O Graph**
- **Statistics > Service Response Time**
- **Analyze > Expert Information**

### Command-line statistics

Protocol hierarchy:

```bash
tshark -r authorized-capture.pcapng -q -z io,phs
```

TCP conversations:

```bash
tshark -r authorized-capture.pcapng -q -z conv,tcp
```

UDP conversations:

```bash
tshark -r authorized-capture.pcapng -q -z conv,udp
```

Expert errors and warnings:

```bash
tshark -r authorized-capture.pcapng -q -z expert
```

Use expert analysis as a diagnostic clue. Not every warning is a defect or
security incident.

---

## 10. Export and automation

### Open an existing capture

```bash
wireshark authorized-capture.pcapng
```

### Read and summarize a capture

```bash
tshark -r authorized-capture.pcapng
tshark -r authorized-capture.pcapng -c 100
```

### Apply a display filter

```bash
tshark -r authorized-capture.pcapng -Y "tcp.flags.reset == 1"
```

### Export selected fields to CSV

```bash
tshark -r authorized-capture.pcapng \
  -Y "http.request" \
  -E header=y \
  -E separator=, \
  -E quote=d \
  -T fields \
  -e frame.time \
  -e ip.src \
  -e http.request.method \
  -e http.host \
  -e http.request.uri \
  > http-requests.csv
```

CSV exports can contain sensitive URLs and metadata. Store and transfer them
using approved controls.

### Export objects

HTTP objects can be exported through:

```text
File > Export Objects > HTTP
```

Exported objects may contain malware, confidential documents, or credentials.
Inspect them in an isolated environment according to incident policy.

### Merge captures

```bash
mergecap -w merged.pcapng capture-one.pcapng capture-two.pcapng
```

Preserve original files and record which captures were merged.

---

## 11. Troubleshooting workflow

1. Define the exact source, destination, protocol, and time window.
2. Select the smallest authorized capture scope.
3. Filter before capture with a narrow BPF expression.
4. Reproduce the issue once and stop capture promptly.
5. Inspect the TCP or UDP stream and packet timeline.
6. Check retransmissions, resets, zero windows, DNS failures, and TLS alerts.
7. Use statistics to identify dominant endpoints or protocols.
8. Extract only the evidence needed for the report.
9. Correlate packet evidence with application and firewall logs.
10. Store captures securely and document the chain of custody.

### High-value reporting fields

- capture interface and scope;
- UTC start and end time;
- source and destination addresses;
- protocol and destination port;
- packet or stream number;
- display filter used;
- first failure and surrounding packets;
- retransmission or reset evidence;
- TLS or application error;
- expected versus observed behavior;
- source and hash of the capture file.

# Nmap: A Practical Network Scanning Guide

Nmap (Network Mapper) is an open-source network discovery and security
auditing tool maintained by an international community. It can identify live
hosts, reachable ports, exposed services, operating systems, network routes,
and additional service characteristics.

> [!IMPORTANT]
> Scan only systems you own or have explicit permission to test. Unauthorized
> scanning may violate laws, organizational policies, or service agreements.
> Before testing, obtain written authorization and define the approved target
> scope, timing, and permitted scan techniques.

## Table of contents

1. [Introduction](#1-introduction)
2. [Myths and common mistakes](#2-myths-and-common-mistakes)
3. [How Nmap works](#3-how-nmap-works)
4. [Basic scanning](#4-basic-scanning)
5. [Host discovery](#5-host-discovery)
6. [Port scanning](#6-port-scanning)
7. [OS and service detection](#7-os-and-service-detection)
8. [Nmap Scripting Engine](#8-nmap-scripting-engine)
9. [Timing and output](#9-timing-and-output)
10. [Reporting and defensive use](#10-reporting-and-defensive-use)
11. [Advanced timing and performance](#11-advanced-timing-and-performance)
12. [Firewall, IDS, and WAF behavior](#12-firewall-ids-and-waf-behavior)
13. [Advanced output and automation](#13-advanced-output-and-automation)
14. [Troubleshooting and debugging](#14-troubleshooting-and-debugging)
15. [Advanced NSE usage](#15-advanced-nse-usage)
16. [Ndiff scan comparison](#16-ndiff-scan-comparison)

---

## 1. Introduction

Nmap is useful in vulnerability assessment and network operations because it
answers questions such as:

- Which systems are reachable?
- Which TCP or UDP ports are exposed?
- Which services are listening?
- Which software and protocol versions are in use?
- How does the network filter or respond to traffic?

It is primarily a **network reconnaissance and analysis tool**, not an
exploitation framework. Gordon Lyon, also known as Fyodor, created Nmap in
1997. It is released under the GNU GPL and is available for Linux, Windows,
macOS, and other platforms.

Nmap should be understood as a network observation tool: it sends probes,
interprets responses, and correlates those responses with fingerprints and
known protocol behavior.

### Career applications

- **Bug bounty and penetration testing:** identify services within an
  approved scope and prioritize them for further assessment.
- **Red team operations:** map reachable systems and understand the attack
  surface.
- **Blue team and SOC:** measure exposure and investigate unexpected scan
  activity.
- **DFIR:** document network-state changes and correlate evidence with
  incident timelines.
- **System and network administration:** troubleshoot access controls,
  published services, and routing.

### Legal and ethical boundaries

Nmap is a legitimate diagnostic utility, but misuse can create serious
problems. The following activities should occur only with permission:

- scanning third-party infrastructure;
- scanning enterprise or government networks;
- testing cloud resources beyond the provider's and account owner's scope;
- repeated, aggressive, or internet-wide scanning.

In authorized personal labs and approved assessments, network traffic may be
captured and compared with firewall or IDS logs to validate what the target
observed.

---

## 2. Myths and common mistakes

### “Nmap is illegal”

The tool is not inherently illegal. Legality and policy compliance depend on
authorization, scope, location, and use. The commands themselves do not grant
permission to scan a target.

### “Nmap is always noisy”

Scan noise depends on configuration. Fast timing, broad targets, many probes,
and repeated scans are more visible. Slower and targeted scans may reduce
traffic, but they do not make unauthorized scanning acceptable or invisible.

### Common beginner mistakes

- scanning random internet targets;
- selecting the fastest timing level without need;
- scanning every port when a limited port set is sufficient;
- skipping scope validation;
- ignoring packet loss and firewall behavior;
- interpreting filtering as service absence;
- assuming an OS or service guess is definitive.

Scanning observes a target's responses. Exploitation attempts to obtain
control or demonstrate impact and is a separate, explicitly authorized
activity.

### When to avoid Nmap

Consider another or more limited approach when:

- authorization is missing or unclear;
- the system is too sensitive for active probing;
- passive monitoring is sufficient;
- the target provider prohibits active scanning;
- service interruption is a concern.

---

## 3. How Nmap works

Nmap sends specially constructed network probes and analyzes returned packets,
timeouts, and protocol state. It combines this information with fingerprints,
service signatures, and confidence calculations.

### Packet crafting and raw sockets

Applications normally delegate packet construction to the operating system.
Nmap can use raw sockets or low-level packet interfaces to control probe
flags, source details, packet contents, and timing.

Elevated privileges are required for some scan types because raw packet
operations are restricted on many operating systems. When privileges are
unavailable, Nmap can use supported operating-system networking APIs, such as
a TCP connect scan.

### TCP handshake

A normal TCP connection uses a three-step handshake:

1. The client sends SYN.
2. An open server responds SYN-ACK.
3. The client sends ACK, or closes the half-open connection in a SYN scan.

Nmap uses these responses to classify ports.

| Nmap result | Typical meaning |
|---|---|
| Open | A service is accepting or responding on the port |
| Closed | A target responds, but no service is listening |
| Filtered | A firewall or other condition prevented a definitive reply |
| Open|Filtered | The result could not distinguish open from filtered |
| Closed|Filtered | The result could not distinguish closed from filtered |

### Latency, retries, and timeouts

Network latency, packet loss, intrusion detection systems, firewalls, and
application behavior affect scan accuracy. Nmap sends retries and waits for
responses according to the selected timing and host condition. Aggressive
timing can create false negatives on slow or lossy networks.

---

## 4. Basic scanning

### Scan one target

```bash
nmap 192.0.2.10
nmap example.com
```

By default, Nmap commonly performs host discovery and scans the most common
TCP ports, identifies their states, and attempts to map ports to known
services.

### Scan multiple targets

```bash
nmap 192.0.2.10 192.0.2.11 example.com
```

### Scan an address range

```bash
nmap 192.0.2.1-50
nmap 192.0.2.1,10,20
```

### Scan a CIDR network

```bash
nmap 192.0.2.0/24
```

### Read targets from a file

```bash
nmap -iL targets.txt
```

The input file may contain IP addresses, hostnames, networks, and CIDR ranges.
Keep it within the authorized scope.

### Scan random targets

```bash
nmap -iR 100
```

Internet-wide or random target selection must not be used without clear
authorization and a legitimate research purpose.

### Exclude targets

```bash
nmap 192.0.2.0/24 --exclude 192.0.2.10
nmap -iL targets.txt --excludefile exclusions.txt
```

Use exclusions for sensitive systems, management gateways, or targets outside
the approved scope.

### Scan IPv6 targets

```bash
nmap -6 2001:db8::10
```

IPv6 targets require IPv6 route reachability and support for the selected scan
type.

---

## 5. Host discovery

Host discovery answers whether a target appears reachable before full port
scanning begins. Modern networks may block ICMP or drop unknown probes, so host
discovery can produce false negatives.

### Skip host discovery

```bash
nmap -Pn 192.0.2.10
```

This forces Nmap to scan the target even if discovery probes receive no reply.

### Ping scan only

```bash
nmap -sn 192.0.2.0/24
```

This checks for live hosts without scanning application ports.

### TCP SYN discovery

```bash
nmap -PS22,80,443 192.0.2.10
```

The SYN discovery option sends TCP SYN probes to the listed ports.

### TCP ACK discovery

```bash
nmap -PA22,80,443 192.0.2.10
```

ACK discovery can help determine reachability through some stateless firewall
configurations.

### UDP discovery

```bash
nmap -PU53,161 192.0.2.10
```

UDP discovery is slower and less reliable because many hosts send no
application response.

### SCTP discovery

```bash
nmap -PY3868 192.0.2.10
```

SCTP is primarily used in specialized telecom and signaling environments.

### ICMP discovery

```bash
nmap -PE 192.0.2.10
nmap -PP 192.0.2.10
nmap -PM 192.0.2.10
```

- `-PE` sends ICMP echo requests.
- `-PP` sends ICMP timestamp requests.
- `-PM` sends ICMP address-mask requests.

Address-mask requests are a legacy technique and are not commonly useful on
modern networks.

### IP protocol ping

```bash
nmap -PO1,6,17 192.0.2.10
```

This probes selected IP protocol numbers.

### Local-network ARP discovery

```bash
nmap -PR 192.0.2.0/24
```

ARP discovery is usually the fastest and most reliable host-discovery method
on an IPv4 Ethernet LAN.

### Traceroute

```bash
nmap --traceroute 192.0.2.10
```

This identifies the network route when combined with a scan that generates
suitable probes.

### DNS resolution

```bash
nmap -R 192.0.2.10
nmap -n 192.0.2.10
nmap --system-dns 192.0.2.10
nmap --dns-servers 9.9.9.9,1.1.1.1 192.0.2.10
```

- `-R` requests reverse DNS resolution.
- `-n` disables DNS resolution.
- `--system-dns` uses the operating system resolver.
- `--dns-servers` selects custom resolvers.

### List targets without scanning

```bash
nmap -sL 192.0.2.0/24
nmap -sL -iL targets.txt
```

This verifies expansion and DNS resolution without sending packets to the
targets.

---

## 6. Port scanning

### TCP connect scan

```bash
nmap -sT 192.0.2.10
```

The operating system completes TCP connections. It requires no raw-socket
privilege, but it is more likely to be logged by application and security
systems.

### TCP SYN scan

```bash
sudo nmap -sS 192.0.2.10
```

The SYN scan is the default scan mode when Nmap has sufficient privileges.
Nmap sends SYN, interprets SYN-ACK or RST, and avoids completing the normal
TCP handshake.

### UDP scan

```bash
sudo nmap -sU 192.0.2.10
```

UDP has no handshake, so interpretation is more complex:

- an ICMP port-unreachable response generally indicates a closed port;
- no response may mean open or filtered;
- application-specific probes can improve identification.

UDP scans are slower than equivalent TCP scans.

### Port selection

```bash
nmap -p 22,80,443 192.0.2.10
nmap -p 1-1024 192.0.2.10
nmap -p- 192.0.2.10
nmap --top-ports 100 192.0.2.10
nmap -p U:53,161,T:22,80,443 192.0.2.10
```

Prefer a focused port list during authorized assessments, especially on
production systems.

### NULL, FIN, and Xmas scans

```bash
sudo nmap -sN 192.0.2.10
sudo nmap -sF 192.0.2.10
sudo nmap -sX 192.0.2.10
```

These TCP scans use unusual or absent flag combinations:

- `-sN` sends no TCP flags;
- `-sF` sends FIN;
- `-sX` sends FIN, PSH, and URG.

RFC behavior may return RST for a closed port and no response for an open port,
but modern operating systems and firewalls can differ.

### Custom TCP flag scan

```bash
sudo nmap --scanflags FIN,PSH,URG 192.0.2.10
```

Custom flag combinations are useful for evaluating unusual firewall rules or
for training and lab demonstrations.

### ACK scan

```bash
sudo nmap -sA 192.0.2.10
```

An ACK scan does not determine open ports. It primarily distinguishes filtered
from unfiltered responses and may reveal firewall state.

### IP protocol scan

```bash
sudo nmap -sO 192.0.2.10
```

This identifies which IP protocols appear to be supported, such as TCP, UDP,
ICMP, or GRE.

### Ethernet- and IP-layer sending

```bash
sudo nmap --send-eth 192.0.2.10
sudo nmap --send-ip 192.0.2.10
```

- `--send-eth` sends directly through an Ethernet interface.
- `--send-ip` sends at the IP routing layer.

Use these only with appropriate network access and authorization.

### Scan selection summary

| Goal | Option |
|---|---|
| Standard privileged scan | `-sS` |
| Scan without raw-socket privileges | `-sT` |
| UDP services | `-sU` |
| Firewall state mapping | `-sA` |
| NULL/FIN/Xmas behavior | `-sN`, `-sF`, `-sX` |
| Custom TCP flags | `--scanflags` |
| IP protocol discovery | `-sO` |

---

## 7. OS and service detection

### Service and version detection

```bash
nmap -sV 192.0.2.10
nmap -sV --version-all 192.0.2.10
nmap -sV --version-light 192.0.2.10
```

Service detection sends protocol-specific probes and matches responses to
Nmap's service fingerprint database.

### Operating-system detection

```bash
sudo nmap -O 192.0.2.10
sudo nmap -O -v 192.0.2.10
sudo nmap -O --osscan-limit 192.0.2.10
sudo nmap -O --osscan-guess 192.0.2.10
sudo nmap -O --fuzzy 192.0.2.10
```

Nmap analyzes TCP/IP response behavior and compares it with an OS fingerprint
database. OS detection is probabilistic, not proof.

- `-O -v` increases fingerprint detail.
- `--osscan-limit` skips OS detection when insufficient open and closed ports
  are available.
- `--osscan-guess` and `--fuzzy` allow broader OS matching.

For the most reliable OS inference, provide at least one open and one closed
port if possible.

### Combine OS and service detection

```bash
sudo nmap -O -sV 192.0.2.10
sudo nmap -sS -O 192.0.2.10
```

### Aggressive scan

```bash
sudo nmap -A 192.0.2.10
```

`-A` enables several intrusive or high-detail features, including OS
detection, service and version detection, Nmap Scripting Engine scripts, and
traceroute. It is slower and more visible than focused scans.

### Packet tracing

```bash
sudo nmap -O --packet-trace 192.0.2.10
```

Packet tracing is useful for lab demonstrations and debugging unexpected
scanner behavior.

### Explainable reporting

```bash
sudo nmap -O -sV --reason 192.0.2.10
sudo nmap -A --reason 192.0.2.10
```

The `--reason` option shows why Nmap assigned a port state, making reports and
findings easier to validate.

---

## 8. Nmap Scripting Engine

The Nmap Scripting Engine (NSE) provides scripts for discovery, enumeration,
configuration auditing, and controlled vulnerability checks.

### Run default scripts

```bash
nmap -sC 192.0.2.10
```

Default scripts are usually safer and less intrusive than every available
category.

### Run specific scripts

```bash
nmap --script http-title 192.0.2.10
nmap --script http-headers,http-title -p 80,443 192.0.2.10
nmap --script ssl-enum-ciphers -p 443 192.0.2.10
```

### Run script categories

```bash
nmap --script discovery 192.0.2.10
nmap --script auth 192.0.2.10
nmap --script vuln 192.0.2.10
nmap --script safe 192.0.2.10
```

Script categories can contain substantially different behavior. Review scripts
before running them against production systems.

### Inspect scripts

```bash
nmap --script-help ssl-enum-ciphers
nmap --script-help http-title
nmap --script-updatedb
```

NSE scripts can require arguments, send application requests, or trigger
authentication. Confirm provider rules and authorization before running
intrusive categories.

---

## 9. Timing and output

### Timing templates

```bash
nmap -T0 192.0.2.10
nmap -T1 192.0.2.10
nmap -T2 192.0.2.10
nmap -T3 192.0.2.10
nmap -T4 192.0.2.10
nmap -T5 192.0.2.10
```

Timing templates range from `T0`, the slowest, to `T5`, the fastest. Template
`T3` is Nmap's normal balance. `T4` is suitable for fast and reliable networks;
`T5` can increase packet loss and false results.

### Precision timing

```bash
nmap --min-rate 100 --max-retries 2 192.0.2.10
nmap --host-timeout 10m 192.0.2.10
nmap --scan-delay 1s 192.0.2.10
```

Use conservative timing in production and sensitive environments.

### Verbosity and debugging

```bash
nmap -v 192.0.2.10
nmap -vv 192.0.2.10
nmap -d 192.0.2.10
nmap --packet-trace 192.0.2.10
```

### Save text output

```bash
nmap -oN scan-results.txt 192.0.2.10
```

### Save XML output

```bash
nmap -oX scan-results.xml 192.0.2.10
```

XML is useful for automated parsing and report generation.

### Save grepable output

```bash
nmap -oG scan-results.gnmap 192.0.2.10
```

Grepable output is retained for compatibility but XML is generally preferred
for modern processing.

### Save all standard formats

```bash
nmap -oA assessment-results 192.0.2.10
```

This creates a normal text file, XML file, and grepable file with the
`assessment-results` base name.

### Show open ports only

```bash
nmap --open 192.0.2.10
```

---

## 10. Reporting and defensive use

Recommended baseline for an authorized, non-invasive service assessment:

```bash
nmap -Pn -sT -sV -p 22,80,443 -oA assessment-example example.com
```

A stronger lab or test environment assessment can include OS detection and
default scripts:

```bash
sudo nmap -Pn -A -p 22,80,443 -T3 -oA deep-assessment example.com
```

### Useful report fields

Record:

- authorization and scope;
- exact command and timestamp;
- source IP address;
- target IP address and hostname;
- scan timing and duration;
- port and protocol;
- observed state;
- service guess and version;
- reason field;
- OS fingerprint confidence;
- limitations and packet loss;
- firewall or IDS observations.

### Defensive workflow

1. Confirm written authorization and scope.
2. Start with host discovery and a limited port set.
3. Record timestamps and source addresses.
4. Validate surprising results with a second controlled scan.
5. Correlate responses with firewall, load balancer, and IDS logs.
6. Use service probes instead of assumptions where protocol behavior matters.
7. Report exposures and remediation priorities without exaggerating
   certainty.

Nmap identifies reachable states and evidence; it does not prove exploitation,
impact, or ownership.

---

## 11. Advanced timing and performance

Timing controls packet rate, retries, parallelism, host timeouts, and waiting
periods. Timing templates are the simplest starting point:

```bash
nmap -T0 <target>
nmap -T1 <target>
nmap -T2 <target>
nmap -T3 <target>
nmap -T4 <target>
nmap -T5 <target>
```

| Template | Typical use | Behavior |
|---|---|---|
| `T0` | Extremely sensitive or long-distance testing | Paranoid; very slow |
| `T1` | Stealth-focused authorized testing | Slow and cautious |
| `T2` | Production or fragile systems | Lower impact |
| `T3` | Default balanced profile | Normal speed and reliability |
| `T4` | Fast, reliable LAN or WAN | Aggressive; commonly used in pentests |
| `T5` | Controlled laboratories | Fastest; can lose accuracy |

### Combine timing with detection

```bash
sudo nmap -O -T3 <target>
sudo nmap -O -T4 <target>
sudo nmap -O -T2 <target>
sudo nmap -O --osscan-guess -T4 <target>
nmap -sV -T3 <target>
nmap -sV -T4 <target>
nmap -sV --version-all -T4 <target>
```

Fast timing is not inherently stealthier. It generally creates more visible
traffic and can trigger rate limits.

### Time formats

Nmap accepts units with time options:

```bash
nmap --host-timeout 300000 <target>
nmap --host-timeout 300s <target>
nmap --host-timeout 5m <target>
nmap --host-timeout 1h <target>
```

Without a unit, many timing values are interpreted in milliseconds.

### Parallelism

```bash
nmap --min-parallelism 100 <target>
nmap --max-parallelism 1 <target>
```

- `--min-parallelism` requests at least the stated number of concurrent
  probes.
- `--max-parallelism` limits concurrent probes.
- Higher parallelism can improve speed but increase load and packet loss.

### Host groups

```bash
nmap --min-hostgroup 30 192.0.2.0/24
nmap --max-hostgroup 10 192.0.2.0/24
```

Host grouping controls how many targets Nmap processes together. Smaller
groups reduce burst traffic and are easier on sensitive networks.

### RTT, retries, and host timeouts

```bash
nmap --initial-rtt-timeout 5s <target>
nmap --max-rtt-timeout 400ms <target>
nmap --max-retries 1 <target>
nmap --host-timeout 1m <target>
```

- Initial RTT timeout controls the starting response wait.
- Maximum RTT timeout caps response waits.
- Fewer retries are faster but less reliable.
- Host timeout stops work on a host after the defined period.

### Packet TTL

```bash
nmap --ttl 64 <target>
```

TTL controls how many network hops a packet may cross. Unusually high or low
values can affect routing, tracing, or packet filtering.

### Scan delays and packet rates

```bash
nmap --scan-delay 5s <target>
nmap --max-scan-delay 300ms <target>
nmap --min-rate 30 <target>
nmap --max-rate 30 <target>
nmap --max-rate 0.1 <target>
```

`--max-rate 0.1` sends roughly one packet every 10 seconds, subject to Nmap's
probe grouping. Use rate limits for fragile systems or cloud environments,
but verify provider limits before scanning.

### TCP RST rate handling

```bash
nmap --defeat-rst-ratelimit <target>
```

This option changes retry behavior when a target appears to use TCP RST rate
limiting. It can improve visibility in unusual networks, but may reduce
accuracy and is not a substitute for responsible targeting.

---

## 12. Firewall, IDS, and WAF behavior

Firewall and intrusion-detection evasion techniques can disrupt services,
spoof third parties, consume logs, or violate authorization. Use them only in
an approved lab or assessment and never to evade ownership or
provider controls.

### Packet fragmentation

```bash
sudo nmap -f <target>
sudo nmap --mtu 16 <target>
sudo nmap --mtu 24 <target>
sudo nmap -f --send-eth <target>
```

`-f` fragments packets into smaller pieces. `--mtu` controls the fragmentation
size and must normally be a multiple of 8. Modern operating systems and
firewalls reassemble or inspect traffic, so fragmentation is not reliably
stealthy.

### Decoy hosts

```bash
nmap -D RND:10 <target>
nmap -D 192.0.2.10,192.0.2.11,ME <target>
```

Decoys generate additional source addresses in some scan types. They can
overload logs and may use addresses owned by other people or networks. Use
decoys only in controlled tests that authorize and account for the traffic.

### Idle or zombie scan

```bash
sudo nmap -sI <zombie-host> <target>
```

The idle scan uses IP ID behavior on a compatible third-party zombie host.
The zombie must satisfy the required idle and predictability conditions.
This technique is generally unsuitable for internet use because it depends on
external systems and can expose an unrelated host to traffic.

### Fixed source port

```bash
nmap --source-port 53 <target>
nmap -g 53 <target>
```

Some legacy or misconfigured firewalls trust traffic based on source port.
Using a source port does not make traffic authorized, and modern stateful
firewalls may reject it.

Other commonly trusted ports include 20 for FTP data and 67 for DHCP, where
applicable.

### Random packet data

```bash
nmap --data-length 25 <target>
```

Appending data changes packet size and can test parsers or signature matching.
It does not guarantee evasion.

### Randomize host order

```bash
nmap --randomize-hosts 192.0.2.100-254
```

Random host order may reduce sequential traffic patterns during authorized
large-scope scans.

### MAC address spoofing

```bash
sudo nmap --spoof-mac 0 <target>
sudo nmap --spoof-mac Apple <target>
sudo nmap --spoof-mac 00:11:22:33:44:55 <target>
```

MAC spoofing only applies on local Ethernet segments. A value of `0` selects
a random MAC; a vendor name or complete MAC address selects a specific
address. Network switches may prevent the spoofed address from communicating.

### Invalid checksums

```bash
sudo nmap --badsum <target>
```

Nmap sends invalid-checksum packets. Correct protocol stacks should discard
them. Any response can indicate unusual firewall or network-stack behavior,
not a confirmed vulnerability.

### Other testing controls

Defensive teams should test controls using explicit authorization and
documented rules of engagement. Capture and compare:

- Nmap source address and timing;
- firewall or WAF logs;
- IDS/IPS alerts;
- packet samples;
- packet-loss and retry patterns;
- application or service logs.

---

## 13. Advanced output and automation

Nmap supports multiple output formats for manual analysis and automation.

| Option | Format | Recommended use |
|---|---|---|
| `-oN` | Normal text | Human-readable reports |
| `-oX` | XML | Automation and structured reporting |
| `-oG` | Grepable | Legacy scripts and quick filtering |
| `-oA` | All standard formats | Most assessments |
| `-oS` | 1337-style joke format | Demonstrations only |

### Text output

```bash
nmap -oN scan.txt <target>
nmap --append-output -oN scan.txt <target>
```

Without `--append-output`, normal output files are overwritten.

### XML output

```bash
nmap -oX scan.xml <target>
nmap -webxml -oX scan.xml <target>
nmap --stylesheet https://nmap.org/data/nmap.xsl -oX scan.xml <target>
nmap --no-stylesheet -oX scan.xml <target>
```

XML is the preferred structured format for modern tools and `ndiff`.

### Grepable output

```bash
nmap -oG scan.gnmap -F -O 192.0.2.0/24
grep "Windows" scan.gnmap
grep " 80/open/tcp/" scan.gnmap
```

Grepable output is deprecated and less flexible than XML. It remains useful
for simple shell pipelines and legacy scripts.

### All standard formats

```bash
nmap -oA assessment <target>
```

This creates:

- `assessment.nmap`
- `assessment.xml`
- `assessment.gnmap`

### Progress statistics

```bash
nmap --stats-every 5s <target>
nmap --stats-every 1m <target>
```

For long scans, progress output is useful to confirm the scan is active and
estimate remaining work.

### 1337-style output

```bash
nmap -oS scan.txt <target>
```

This is an intentionally stylized joke format and should not be used for
professional reports or automation.

---

## 14. Troubleshooting and debugging

### Help and version

```bash
nmap -h
nmap -V
man nmap
```

The full manual is available with `man nmap` on Unix-like systems. On Windows,
use the official Nmap documentation.

Keeping Nmap current is important for updated fingerprints, scripts, operating
systems support, and bug fixes.

### Verbosity

```bash
nmap -v <target>
nmap -vv <target>
```

Verbose output shows scan phases, discovered hosts, response behavior, and
progress.

### Debugging

```bash
nmap -d <target>
nmap -d9 <target>
```

Levels range from low to very detailed. Level 9 can generate substantial
output and should be used only for focused diagnosis.

### Port-state reason

```bash
nmap --reason <target>
nmap --reason --open <target>
```

Common responses include SYN-ACK for an open SYN-scan port and RST or
connection-refused results for closed ports. No response may indicate
filtering or packet loss.

### Packet tracing

```bash
nmap --packet-trace <target>
nmap --packet-trace -oN packet-trace.txt <target>
```

Packet tracing shows sent and received packets. Redirect long traces to a file
for review.

### Interface and routing diagnostics

```bash
nmap --iflist
nmap -e eth0 <target>
```

`--iflist` displays interfaces, addresses, MAC addresses, and routing
information. `-e` selects a network interface for the scan.

Platform-specific network commands include `ip addr`, `ip route`, `ifconfig`,
and `netstat` on Unix-like systems, and `ipconfig` and `netstat` on Windows.

---

## 15. Advanced NSE usage

The Nmap Scripting Engine (NSE) attaches scripts to discovered services and
can perform protocol enumeration or configuration checks. NSE scripts can
authenticate, enumerate, make external requests, or trigger application
behavior, so they require explicit authorization.

### Run individual and multiple scripts

```bash
nmap --script whois-domain scanme.nmap.org
nmap --script "smtp*" <target>
nmap --script http-title,http-headers -p 80,443 <target>
```

Individual scripts are the safest and most predictable. Wildcards increase
coverage but can cause substantial traffic.

### Script arguments

```bash
nmap --script http-headers --script-args http-headers.path=/ <target>
nmap --script smb-os-discovery --script-args=smbdomain=LAB <target>
```

Script arguments vary by script. Inspect help before using credentials or
high-impact options:

```bash
nmap --script-help <script-name>
nmap --script-help http-headers
nmap --script-help smb-os-discovery
```

### Script categories

| Category | Purpose |
|---|---|
| `default` | Common, lower-risk checks |
| `safe` | Scripts designed to avoid major disruption |
| `discovery` | System, share, or configuration discovery |
| `auth` | Authentication behavior |
| `vuln` | Known-vulnerability checks |
| `intrusive` | Higher-impact scripts |
| `malware` | Backdoor or malware indicators |
| `external` | Third-party services |
| `all` | Every available script |

### Category expressions

```bash
nmap --script default <target>
nmap -sC <target>
nmap --script malware,vuln <target>
nmap --script "default and safe" <target>
nmap --script "default or discovery" <target>
nmap --script "not intrusive" <target>
```

Script category expressions provide precise coverage:

- comma-separated categories mean union;
- `and` requires membership in all listed categories;
- `or` requires membership in at least one;
- `not` excludes matching categories.

### Script tracing

```bash
nmap --script default --script-trace <target>
nmap --script default --script-trace <target> > trace.txt
```

Script tracing records script packets and protocol responses. It is valuable
for diagnosing silent failures or unexpected network blocks.

### Update the script database

```bash
nmap --script-updatedb
```

Run this after adding, removing, or updating NSE scripts so Nmap refreshes its
script index and category database.

### External API scripts

External scripts may contact third-party APIs and send target information
outside the authorized environment. Never place API keys in shell history or
source-controlled files.

```bash
nmap --script shodan-api --script-args shodan-api.apikey="$SHODAN_API_KEY" <target>
```

Export the key from a secret manager or environment for this shell session.
Confirm whether the target, provider, and organization permit external API
queries.

---

## 16. Ndiff scan comparison

Ndiff compares two Nmap XML scan files and identifies changed hosts, ports,
services, and operating-system information.

Create comparable XML baselines:

```bash
nmap -sV -oX baseline.xml 192.0.2.0/24
nmap -sV -oX current.xml 192.0.2.0/24
```

Use the same scope and as similar a timing profile as possible to reduce
false differences.

### Compare two results

```bash
ndiff baseline.xml current.xml
```

Ndiff marks removed or changed information from the first scan with `-` and
added or changed information from the second scan with `+`.

For example:

```text
-80/tcp open http
```

would indicate that port 80/open HTTP appeared in the first scan but not in
the second.

### Verbose comparison

```bash
ndiff -v baseline.xml current.xml
```

Verbose mode shows unchanged information and full context. It is more useful
for detailed investigations and reports.

### XML comparison output

```bash
ndiff --xml baseline.xml current.xml
ndiff --xml baseline.xml current.xml > ndiff.xml
```

XML output supports automation, archival, and report generation.

### Typical review uses

- monitor new or closed ports;
- detect unexpected service or version changes;
- track network drift;
- compare pre-change and post-change states;
- support incident-response timelines;
- verify approved infrastructure changes.

Interpret Ndiff changes cautiously. Differences can result from timing, DNS,
firewall behavior, packet loss, service restarts, or scan configuration rather
than a security event.

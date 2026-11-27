# Zeek

## Purpose

Zeek is a network analysis framework that turns observed traffic into structured
protocol logs. It is useful for network visibility and retrospective analysis.

## Overview

Protocol analyzers and scripts transform packet observations into timestamped
records that can be correlated with other security telemetry.

## Common outputs

| Log | Content |
|---|---|
| `conn.log` | Network connections, endpoints, bytes, duration, and state |
| `dns.log` | DNS queries and responses |
| `http.log` | HTTP method, host, URI, status, and headers |
| `ssl.log` | TLS metadata and certificates |
| `smtp.log` | Mail protocol details |
| `files.log` | Observed files and hash information |
| `notice.log` | Zeek-detected notable activity |

## Use cases

- Identify unusual outbound connections.
- Build domain and host history.
- Review TLS certificate and server details.
- Correlate network flows with endpoint process activity.
- Generate behavioral detections from structured data.

## Recommended workflow

1. Define the time range and known source or destination.
2. Start with connection and protocol logs.
3. Pivot to DNS, HTTP, TLS, or file logs.
4. Correlate the network record with endpoint and identity data.
5. Verify whether a domain or host belongs to an approved service.
6. Preserve relevant log lines and query parameters.

> [!IMPORTANT]
> Deploy Zeek only on authorized capture points and protect generated logs as
> potentially sensitive network evidence.

## Installation

Install a supported Zeek release using the official platform instructions;
pre-built packages are available for common Unix-like systems. Validate the
build and scripts before deployment. For PCAP analysis, work from a verified
copy and use a clean case directory so generated logs are not mixed with
existing evidence.

## Usage

Analyze an approved local capture from a clean output directory:

```bash
mkdir -p ./zeek-output
cd ./zeek-output
zeek -r ../sample.pcap LogAscii::use_json=T
```

Zeek writes structured JSON logs, including `conn.log`, to the current
directory. The connection `uid` can be used to correlate related records
across protocol logs.

| Option | Purpose |
|---|---|
| `-r <file>` | Read a PCAP file instead of monitoring a live interface. |
| `-C` | Ignore checksum validation when the capture is known to have offload-related checksum artifacts. |
| `-e <script>` | Execute a specified Zeek script. Review script behavior before use. |
| `LogAscii::use_json=T` | Write ASCII log output in JSON format. |

## Command reference

The `-r` example processes a local capture; inspect the installed help and
official documentation for options supported by the deployed Zeek release.

## Examples

Running Zeek against a local capture produces structured connection and
protocol logs without printing one line per packet to the terminal. Check the
log timestamps, packet coverage, and capture provenance before drawing
conclusions.

## Requirements and dependencies

Live monitoring requires an approved capture interface and sufficient
permissions. Plan CPU, memory, disk, and log-forwarding capacity for expected
traffic volume; PCAP analysis needs read access to a verified capture copy.

## Limitations and troubleshooting

Performance and packet loss depend on sensor capacity. Encrypted payloads,
capture gaps, unsupported protocols, and script configuration limit
visibility. Check capture-loss indicators and script errors; Zeek logs are
evidence, not proof of malicious intent.

## Additional resources

- [Zeek documentation](https://docs.zeek.org/)
- [Zeek source repository](https://github.com/zeek/zeek)

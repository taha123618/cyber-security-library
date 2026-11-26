# WhatWeb

## Purpose

WhatWeb identifies technologies used by web sites from signatures in headers,
page content, and other observable responses. Its plugins can recognize
frameworks, servers, and applications.

## Overview

WhatWeb compares HTTP response details with plugin signatures to infer
software and framework technologies. Fingerprints are clues, not a definitive
software inventory or vulnerability assessment.

## Use cases

- Create a technology inventory for approved web properties.
- Support low-impact initial triage and configuration review.
- Compare observed technologies with an organization's known baseline.

## Installation

WhatWeb is written in Ruby. On Debian-derived distributions, install the
distribution package when available:

```bash
sudo apt install whatweb
```

For macOS, Windows, or other Linux distributions, follow the upstream
repository's Ruby and package instructions. Confirm the installed version and
plugin set before using it. In production, use only conservative checks and
approved request rates.

## Usage

WhatWeb fingerprints web technologies based on HTTP responses. Use only a
local lab application or an explicitly authorized website. Start by checking
the installed version and supported options:

```bash
whatweb --help
```

## Command reference

| Option | Purpose |
|---|---|
| `-a <level>` | Set the aggression level; higher levels send more requests. |
| `--no-errors` | Suppress transport errors from normal output. |
| `--log-json=<file>` | Save JSON-formatted results where supported. |
| `--user-agent <value>` | Set a request User-Agent string. |
| `--help` | Display supported options. |

## Examples

```bash
whatweb -a 1 --no-errors --log-json=whatweb.json http://127.0.0.1:8080/
```

Fingerprints the local training web application on port 8080 using the
lowest aggression level and writes a JSON report. Change the address only to
an application explicitly within assessment scope; even fingerprinting
generates requests.

## Recommended workflow

1. Use an approved URL list and decide whether redirects or virtual hosts are within scope.
2. Start with conservative identification settings and avoid probing unrelated linked destinations.
3. Treat fingerprints as version clues with confidence levels, not as vulnerability confirmation.
4. Validate technology ownership with application teams and use approved scanners for any separately authorized testing.

## Requirements and dependencies

Requires Ruby and compatible plugin dependencies. Network access is needed
for the selected HTTP endpoint; proxies, TLS settings, and authentication
may affect the response. Avoid putting credentials directly in shell history.

## Limitations and troubleshooting

Technology identification is signature-based and can be incomplete or
incorrect. Higher aggression levels can issue additional requests and
potentially trigger application controls. Confirm findings from response
evidence, use the lowest suitable aggression level, and do not expand scope
to troubleshoot a missing fingerprint.

## Additional resources

- [WhatWeb repository](https://github.com/urbanadventurer/WhatWeb)

## Safety

Confirm ownership or authorization before probing a site. Technology
fingerprints may be incomplete or inaccurate and should be manually verified.

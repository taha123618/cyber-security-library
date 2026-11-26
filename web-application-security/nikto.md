# Nikto

## Purpose

Nikto checks web servers for known risky configurations, outdated components,
and commonly exposed files. It compares responses with maintained test data.

## Overview

Nikto sends a set of web-server checks and compares responses with its test
database. The number and type of requests depend on selected plugins,
options, server behavior, and database version.

## Use cases

- Perform a scoped web-server hygiene check.
- Identify findings that need manual validation and owner review.
- Re-test a system after an approved configuration change.

## Installation

On Debian-derived distributions, Nikto is available from the package manager:

```bash
sudo apt install nikto
```

Other systems can use the upstream repository and its Perl prerequisites.
Use a trusted package source, update the test database, and confirm the
installed version. Keep assessment output and any authentication settings
private.

## Usage

Nikto sends web requests to compare server behavior with its checks. Use only
a local lab application or an explicitly approved server, preferably during
a scheduled test window. Check help before setting request or plugin options:

```bash
nikto -Help
```

## Command reference

| Option | Purpose |
|---|---|
| `-host <url>` | Select an in-scope web server. |
| `-port <port>` | Select the approved service port. |
| `-output <file>` | Write a report to a file. |
| `-Format <type>` | Select an output format supported by the installed version. |
| `-Help` | Display version-specific options. |

## Examples

```bash
nikto -host http://127.0.0.1:8080 -output nikto-lab.txt
```

Runs checks against the local training server and writes findings to a local
report. The test service must be deliberately started by the learner; do not
replace loopback with an external host unless it is explicitly in scope.
Review request volume and stop the test if service health changes.

## Recommended workflow

1. Select a staging server or specifically authorized host and coordinate the test window with its owner.
2. Review the requested checks and keep request volume within the agreed service limit.
3. Correlate reported paths and headers with server configuration; avoid exposing retrieved content in reports.
4. Verify hardening changes with the owner and record the Nikto version and scan scope.

## Requirements and dependencies

Requires Perl and network access to the authorized test service. TLS,
authentication, proxy settings, and test-database updates affect results.
Use a dedicated test account and avoid credentials in shell history.

## Limitations and troubleshooting

Checks can produce false positives, miss application-specific flaws, or
create load and trigger security controls. Findings need manual validation.
Keep the scan window and host scope narrow, and do not increase test intensity
to troubleshoot a service response.

## Additional resources

- [Nikto repository](https://github.com/sullo/nikto)
- [Linux command reference](../Linux.md)

## Safety

Requests can be noisy and may trigger alerts. Test only approved servers,
coordinate the test window, and validate findings before remediation.

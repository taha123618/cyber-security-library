# OWASP Amass

## Purpose

Amass maps an organization's external attack surface, especially DNS names,
host relationships, and infrastructure visible through supported data sources.
It supports multiple collection modes and can correlate results into an
asset graph.

## Overview

Amass can correlate DNS names, addresses, certificates, and other source
observations into an asset graph. The selected collection mode controls
whether it queries passive sources or performs active DNS work.

## Use cases

- Build and maintain an authorized inventory of organization-owned domains.
- Identify changes in known external assets for defensive review.
- Correlate passive-source results with approved internal asset records.

## Installation

Use a release binary for the operating system from the official repository,
or install through a package manager when available. With Go installed, check
the current upstream instructions before building; the Go module path and
build requirements can change between major releases. Pin a release for
repeatable inventories. Some data sources need API credentials, which must
remain in a protected configuration file or secret store.

## Usage

Amass provides multiple enumeration modes and data sources. Prefer passive
collection for initial inventory, and run active modes only with a written
assessment plan. Check the installed version's available subcommands:

```bash
amass --help
amass enum --help
```

## Command reference

| Command or option | Purpose |
|---|---|
| `amass enum` | Run domain enumeration; the selected mode determines collection behavior. |
| `-d <domain>` | Specify an approved domain for enumeration. |
| `-passive` | Request passive collection where supported by the installed version. |
| `-help` / `--help` | Display command or subcommand help. |
| `-o <file>` | Write results to a file where supported by the installed version. |

## Examples

```bash
amass enum -passive -d <owned-domain.example> -o amass-results.txt
```

Replace the placeholder only with a domain explicitly in scope. Passive
enumeration queries configured data sources; it does not establish that a
discovered hostname is reachable or approved for testing. Confirm options
with `amass enum --help` for the installed release.

## Recommended workflow

1. Start with the organization's approved root domains and select passive sources appropriate to the collection policy.
2. Record configured providers, API quotas, and whether active DNS resolution is enabled.
3. Normalize and deduplicate results, then validate ownership and freshness against authoritative inventory.
4. Schedule a comparable follow-up run and review only meaningful asset changes with owners.

## Requirements and dependencies

Requires a supported OS binary or the Go toolchain for source installation.
Provider-backed sources need network access and may require API keys, quotas,
or paid subscriptions. Keep API credentials in protected configuration and
restrict access to output because it may reveal asset relationships.

## Limitations and troubleshooting

Results can be stale, incomplete, duplicated, or incorrectly attributed.
Coverage varies by mode, provider configuration, and API quota. Database or
output format details can vary by release. Validate discoveries with asset
owners and do not widen the domain scope to resolve missing results.

## Additional resources

- [Amass repository and documentation](https://github.com/owasp-amass/amass)

## Safety and data handling

Validate organization ownership and assessment scope before using active
collection modes. Treat discovered hostnames and provider data as sensitive
reconnaissance output.

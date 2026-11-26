# Shodan

## Purpose

Shodan is a hosted search service that indexes metadata about internet-facing
devices and services. It provides search, monitoring, and API-based access
subject to account and plan limits.

## Overview

Shodan searches previously collected banners and service metadata rather
than performing a live connection for every query. Index timestamps and
account plan affect the detail and freshness returned.

## Use cases

- Review an organization's known public exposure.
- Monitor approved assets for changes in observed services.
- Enrich incident investigations with public service metadata.

## Installation

Basic search is available through the Shodan website. For CLI use, install
the official Python package in an isolated environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install shodan
```

The CLI works on supported Python platforms. Configure an API key using the
documented CLI setup process or a secret manager; do not put the key in shell
history, source control, or shared logs.

## Usage

Shodan returns previously collected public service observations. Limit lookups
to organization-owned assets or assets included in an approved investigation.
Check the CLI version and commands:

```bash
shodan --help
```

## Command reference

| Command | Purpose |
|---|---|
| `shodan init <api-key>` | Configure the local CLI with an API key; use a secure input method and avoid shared history. |
| `shodan host <ip>` | Look up indexed observations for a single authorized IP address. |
| `shodan info` | Display account plan and query credits. |
| `shodan --help` | Display command help. |

## Examples

```bash
shodan host <owned-public-ip>
```

Replace the placeholder with an IP address assigned to the organization or
approved for the case. The command retrieves Shodan's indexed observations;
it does not itself probe the host. Review observation timestamps and
validate against authoritative inventory before treating data as current.

## Recommended workflow

1. Confirm that the query terms refer only to approved organization assets and review account/API limits.
2. Use search results as third-party observations, not proof that a service is currently reachable or vulnerable.
3. Record query time and result provenance, then validate candidate assets through the organization's inventory.
4. Report exposure to the service owner before any active follow-up; never attempt access based solely on a search result.

## Requirements and dependencies

Requires a Shodan account for API access, a supported Python runtime for the
CLI, and internet access. Query and scan capabilities depend on subscription
plan and account credits. Keep API keys restricted and rotate exposed keys.

## Limitations and troubleshooting

Results are snapshots from Shodan's collection and may be stale, incomplete,
or misattributed. Index coverage and query limits depend on plan and time.
Do not treat an indexed banner as proof of current exposure or vulnerability;
confirm with the asset owner and authorized internal telemetry.

## Additional resources

- [Shodan help center](https://help.shodan.io/)

## Safety and data handling

Search results are observations, not proof of vulnerability or authorization.
Limit searches and monitoring to assets the organization is permitted to
review.

# Subfinder

## Purpose

Subfinder performs passive subdomain discovery by querying supported public
data sources. It can normalize and filter results for downstream asset
inventory workflows.

## Overview

Subfinder aggregates subdomain names from passive providers. It does not
establish that a name resolves, is currently controlled by the organization,
or is in scope for active testing.

## Use cases

- Create an initial inventory of subdomains for domains the organization owns.
- Monitor changes to an approved external attack-surface list.
- Enrich defensive investigations with passive DNS-related observations.

## Installation

Subfinder is distributed as a prebuilt binary and through Go or Homebrew.
Homebrew supports macOS and Linux:

```bash
brew install subfinder
```

With Go installed, the upstream Go install is:

```bash
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
```

On Windows, use the matching binary from the official releases. Ensure the
binary or Go `bin` directory is on `PATH`. Pin a release in repeatable
workflows instead of relying on `latest`. API-backed sources may require keys
in the provider configuration file; never commit that file.

## Usage

Subfinder queries passive data sources. Use it only for domains in the
approved asset inventory. Check the installed version and available sources
before configuring provider access:

```bash
subfinder -version
subfinder -ls
```

## Command reference

| Flag | Purpose |
|---|---|
| `-d <domain>` | Specify one approved domain. |
| `-dL <file>` | Read approved domains from a file. |
| `-s <sources>` | Select named sources; use `-ls` to list installed sources. |
| `-o <file>` | Save results to a file. |
| `-oJ` | Write JSON Lines output; source collection can also be recorded. |
| `-rl <n>` | Set a maximum request rate for providers. |
| `-pc <file>` | Select a provider configuration file containing API keys. |
| `-h` | Show version-specific help. |

## Examples

```bash
subfinder -d <owned-domain.example> -silent -o subdomains.txt
```

Replace the placeholder with a domain explicitly in scope. This queries
configured passive sources, writes discovered names to `subdomains.txt`, and
does not validate whether those hosts are live or authorize further testing.
Treat the output as sensitive inventory data.

## Recommended workflow

1. Provide only organization-owned root domains and configure passive sources required by the assessment.
2. Check provider configuration, rate limits, and API-key storage before collection.
3. Normalize output and compare discoveries with DNS and asset-owner records; a discovered name is not authorization to scan it.
4. Archive a dated, access-controlled result and compare later runs for changes.

## Requirements and dependencies

Requires a supported OS binary or Go runtime for source installation and
internet access to configured passive providers. Some providers require API
keys, paid plans, or account-specific rate limits. Use least-privilege
credentials and provider-approved use.

## Limitations and troubleshooting

Results may be stale, incomplete, duplicated, or incorrectly attributed.
Provider quotas, configuration, and changing source coverage affect results.
An output hostname is not proof of current ownership or reachability. If output
is missing, verify provider configuration and source availability without
broadening the approved domain scope.

## Additional resources

- [ProjectDiscovery Subfinder repository](https://github.com/projectdiscovery/subfinder)

## Safety and data handling

Passive discovery does not establish authorization to test discovered systems.
Confirm ownership and scope before any follow-on activity.

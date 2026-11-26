# theHarvester

## Purpose

theHarvester collects publicly available information such as names, email
addresses, hostnames, and related metadata from configured sources.

## Overview

theHarvester collects public search results and metadata exposed by selected
providers. Each provider has different coverage, output fields, and rate
limits, so keep its source and collection time with the results.

## Use cases

- Review an organization's public information exposure.
- Enrich a security-awareness or incident-response investigation.
- Compare public results against an approved asset inventory.

## Installation

The current upstream project requires Python 3.14 and `uv`. Install `uv`
using its official platform-specific instructions, then prepare a source
checkout:

```bash
git clone https://github.com/laramies/theHarvester.git
cd theHarvester
uv sync
```

Follow the upstream installation guide for packaged distributions and other
operating systems. Provider coverage, API requirements, and package support
vary by release; verify the checkout version before use.

## Usage

Run the CLI through the project's environment so its pinned dependencies are
used. Select passive sources deliberately: the target string is sent to
those third-party providers even when the target itself is not contacted.

```bash
theHarvester -h
```

## Command reference

| Option | Purpose |
|---|---|
| `-d <domain>` | Specify the approved domain or search identifier. |
| `-b <source>` | Select a supported source listed by the installed version. |
| `--limit <n>` | Set the shared per-source result cap where supported. |
| `-f <name>` | Save reports using the selected base name. |
| `-r` | Resolve results through DNS; this creates DNS queries and should be scoped. |
| `-h` | Display current command options. |

## Examples

```bash
uv run theHarvester -d <owned-domain.example> -b crtsh,certspotter
```

Replace the placeholder with an authorized domain. The example uses a
pair of passive certificate-transparency sources. Although those providers
are queried rather than the target, they receive the target string. Treat
discovered names and contact information as sensitive and verify provenance.

## Recommended workflow

1. Choose a company or domain identifier in scope and select sources whose terms permit the intended collection.
2. Configure provider keys in the supported settings file and protect them from source control.
3. Review each result's source, age, and confidence; remove personal data that is not necessary to the assessment.
4. Validate relevant assets with owners and document that external providers may receive the search terms.

## Requirements and dependencies

Requires Python 3.14 and `uv` for the current upstream workflow, or the
dependencies bundled by a verified distribution package. Internet access is
needed for selected sources; some require API credentials or paid accounts.
Review each provider's terms, quotas, and observable behavior before use.

## Limitations and troubleshooting

Sources may return zero, partial, duplicated, stale, or misattributed
evidence. Provider limits and source catalogs change; successful execution
does not imply complete coverage. Preserve per-source outcomes and
timestamps, and do not expand identifiers beyond approved scope.

## Additional resources

- [theHarvester repository](https://github.com/laramies/theHarvester)

## Safety and data handling

Use only authorized organization names and domains. Protect collected contact
and infrastructure data as sensitive information.

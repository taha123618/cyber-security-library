# Prowler

## Purpose

Prowler assesses cloud security posture across supported providers. It
includes checks, compliance mappings, and reporting for cloud configuration
and identity controls.

## Overview

Prowler maps cloud provider API observations to security and compliance
checks. The selected provider, account identity, region, and permission set
determine which checks produce evidence.

## Use cases

- Continuously review cloud configuration against an approved baseline.
- Gather evidence for internal or external compliance work.
- Prioritize findings with cloud service owners.

## Installation

Use a supported isolated Python environment. For example, with `pipx`:

```bash
pipx install prowler
```

Container and source installation methods are also available in the upstream
documentation. Pin the Prowler version and check the provider integration
requirements. Do not install cloud scanning tools into production workloads
unless the platform owner approves that deployment.

## Usage

Prowler supports multiple cloud providers. Review the provider-specific help
and requested IAM permissions before configuring credentials. Use only
accounts and regions in the approved assessment scope:

```bash
prowler --help
prowler aws --help
```

## Command reference

| Command or option | Purpose |
|---|---|
| `prowler <provider> --help` | Display provider-specific options without assessing an account. |
| `--profile <name>` | Select a configured local cloud CLI profile where supported. |
| `--region <region>` | Limit checks to an approved provider region where supported. |
| `--output-formats <formats>` | Select supported report formats; verify syntax against the installed version. |
| `--help` | Display available commands and options. |

## Examples

```bash
prowler aws --help
```

Shows AWS-specific options without making cloud API calls. For an actual
assessment, use a dedicated read-only role, explicitly approved account and
region, and the exact syntax documented by the installed release.

## Recommended workflow

1. Confirm provider, account or tenant identifier, regions, and the control packs approved for review.
2. Validate the selected short-lived identity and its read-only permissions before starting an assessment.
3. Review findings by control and resource owner; distinguish failed checks from checks skipped due to permissions or unsupported services.
4. Export a protected report, track owner-approved remediation, and compare results after the next scheduled assessment.

## Requirements and dependencies

Requires a supported Python environment or container runtime, network access
to provider APIs, and provider-specific identity configuration. Use
short-lived credentials and the documented read-only permissions. Validate
the active account and region before any assessment.

## Limitations and troubleshooting

Cloud APIs, permissions, regions, and service coverage vary by provider and
release. Missing permissions can cause incomplete results; reports may reveal
resource names, network configuration, and identity metadata. Review and
redact reports before sharing, and do not broaden scope or grant additional
permissions merely to make a scan complete.

## Additional resources

- [Prowler documentation](https://docs.prowler.com/)

## Safety and data handling

Protect reports and avoid printing credentials or secret values. Confirm the
scope before enabling cloud integrations.

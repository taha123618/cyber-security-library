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

For a scoped AWS assessment, configure a named profile with the organization's
approved read-only role, confirm the active account with the cloud CLI, then
run the provider command with that profile. Avoid passing access keys as
arguments or environment values in shared terminals. Prowler collects cloud
configuration through provider APIs; it is not a local-file-only scan.

## Command reference

| Command or option | Purpose |
|---|---|
| `prowler <provider> --help` | Display provider-specific options without assessing an account. |
| `--profile <name>` | Select a configured local cloud CLI profile where supported. |
| `--region <region>` | Limit checks to an approved provider region where supported. |
| `--output-formats <formats>` | Select supported report formats; verify syntax against the installed version. |
| `--checks <check-id>` | Restrict checks to specified supported check IDs; confirm provider/version syntax first. |
| `--help` | Display available commands and options. |

## Examples

```bash
prowler aws --profile security-readonly --region us-east-1
```

Runs the AWS checks available to the configured `security-readonly` profile
in the named region. Replace both values with approved scope from the asset
inventory; verify the profile's account identity before running. The output
is a point-in-time configuration assessment, so validate findings with
service owners and retain the generated report securely. Use
`prowler aws --help` to verify options supported by the installed release.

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

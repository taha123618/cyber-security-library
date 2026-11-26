# ScoutSuite

## Purpose

ScoutSuite is a multi-cloud security auditing tool that gathers configuration
data and generates reports for supported cloud providers.

## Overview

ScoutSuite queries cloud provider APIs and creates a local report from
resource configuration. It is an assessment snapshot, not continuous
monitoring, and its coverage varies by provider and release.

## Use cases

- Perform a point-in-time review of an authorized cloud account.
- Identify configuration risks for owner-led remediation.
- Compare posture reports across approved environments.

## Installation

ScoutSuite is a Python application. Install it in a dedicated virtual
environment using the official repository instructions:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install scoutsuite
```

Use the corresponding virtual-environment activation command on Windows.
Confirm the supported provider extras and release notes; configure only
short-lived, read-only credentials for explicitly approved accounts.

## Usage

ScoutSuite queries cloud provider APIs and produces a local HTML report.
Review provider-specific help and IAM requirements before configuring the
approved account. Do not pass credentials directly as command-line values:

```bash
scout --help
```

## Command reference

| Command or option | Purpose |
|---|---|
| `scout aws --help` | Show AWS provider options without querying the account. |
| `scout azure --help` | Show Azure provider options without querying the tenant. |
| `--profile <name>` | Select a configured local provider profile where supported. |
| `--report-dir <path>` | Select local report output location where supported. |
| `--help` | Display installed CLI options. |

## Examples

```bash
scout aws --help
```

Displays AWS-specific options without making cloud API calls. For an
authorized assessment, use a dedicated read-only profile and confirm the
account ID and region from the organization's inventory before running the
documented provider command.

## Recommended workflow

1. Select the provider and account from the approved asset inventory, then verify the active identity.
2. Review the provider-specific permissions and report destination before collection.
3. Use the generated report to inspect service sections and validate each configuration observation with its owner.
4. Retain the report under the case policy and compare only equivalent provider scopes and tool versions.

## Requirements and dependencies

Requires Python, network access to cloud APIs, and provider-specific
read-only permissions. Use a configured profile or federated short-lived
credentials and verify which account is active before assessment.

## Limitations and troubleshooting

Coverage varies by provider API, permission set, and ScoutSuite version.
Missing permissions can produce incomplete reports. Reports include
resource identifiers and configuration details; store them securely and
redact before sharing. Do not grant broader roles simply to eliminate
incomplete results.

## Additional resources

- [ScoutSuite repository](https://github.com/nccgroup/ScoutSuite)

## Safety and data handling

Reports may contain sensitive resource metadata. Store them in access-
controlled locations and follow cloud data-retention requirements.

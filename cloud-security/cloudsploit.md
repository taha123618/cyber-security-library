# CloudSploit

## Purpose

CloudSploit provides cloud security posture checks for supported cloud
services. Its repository contains the open-source scanner and related checks.

## Overview

CloudSploit runs provider-specific configuration checks and emits findings
from cloud API responses. Check the upstream project's current maintenance
and provider support before building new workflows around it.

## Use cases

- Review approved cloud configurations for known posture issues.
- Support periodic configuration assessments and remediation tracking.

## Installation

Follow the official repository instructions and review current releases,
supported providers, required permissions, and configuration before adoption.



## Usage

CloudSploit is a Node.js command-line scanner. Follow the current repository
instructions to install dependencies and configure a read-only cloud identity.
Review the requested permissions and provider-specific setup before running a
scan; do not place credentials in shell history or source control.

## Command reference

| Command | Purpose |
|---|---|
| `npm run` | List scripts declared by the checked-out repository without starting a cloud scan. |
| Repository CLI options | Use the scan command and flags documented for the checked-out release; options can change between versions. |

## Examples

```bash
npm run
```

Run this from the repository directory to list available package scripts. It
does not query a cloud account. Use the repository documentation to select a
scan command only after verifying the account, permissions, and scope.

## Recommended workflow

1. Confirm the supported provider, assessment account, and collection permissions with the cloud owner.
2. Use the documented installation and configuration for a read-only assessment identity; avoid embedding secrets in scripts.
3. Classify results by cloud resource and control, then verify them against current provider configuration.
4. Track changes with service owners and rerun the same scoped checks; note feed and tool versions when comparing reports.

## Requirements and dependencies

Requires an authorized provider account, network access, and provider-specific IAM roles. Prefer short-lived credentials and least privilege.

## Limitations and troubleshooting

Cloud provider APIs and check coverage change over time, and this project's
maintenance status should be verified before adoption. Missing permissions
can make results incomplete. Check the latest release, supported providers,
and security advisories before deployment; protect reports containing
resource metadata and do not grant broader roles simply to complete a scan.

## Additional resources

- [CloudSploit repository](https://github.com/aquasecurity/cloudsploit)

## Safety and data handling

Use scoped, least-privilege cloud credentials and protect generated reports.
Reassess project maintenance and compatibility before deploying in production.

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

CloudSploit is a Node.js application. On an analyst workstation, install a
Node.js release supported by the checked-out project, obtain the source from
the official repository, and install the project's dependencies from the
repository directory:

```bash
git clone https://github.com/aquasecurity/cloudsploit.git
cd cloudsploit
npm install
```

`npm install` installs dependencies without starting a cloud scan. On
Windows, use a supported Node.js installation and run the same npm command
in PowerShell from the project directory. Verify current release activity,
provider support, and installation instructions before adopting the scanner;
do not install it on a production workload.



## Usage

CloudSploit is a Node.js command-line scanner. First inspect scripts exposed
by the checked-out version, then use its provider-specific instructions to
configure a read-only cloud identity. A scan queries provider APIs and may
collect resource metadata, so verify account identity and scope before
running it. Keep credentials in the provider's supported credential store,
not in shell history or source control.

The upstream quick start uses `./index.js -h` to display CLI options after
installing dependencies. Review options for the exact checked-out release
before selecting a provider, compliance pack, or output format.

## Command reference

| Command | Purpose |
|---|---|
| `npm run` | List scripts declared by the checked-out repository without starting a cloud scan. |
| Repository CLI options | Use the scan command and flags documented for the checked-out release; options can change between versions. |
| `npm install` | Install dependencies from the checked-out project without launching the scanner. |
| `./index.js -h` | Display CLI options without starting a cloud scan. |

## Examples

```bash
./index.js -h
```

Run this from the repository directory to display the checked-out release's
options. It does not query a cloud account. Use the repository documentation
to select a scan command only after verifying the account, permissions, and
scope.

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

# Checkov

## Purpose

Checkov statically analyzes infrastructure-as-code, container configuration,
and supported cloud policies. It provides checks and policy controls that can
be integrated into development pipelines.

## Overview

Checkov evaluates infrastructure-as-code and policy definitions from local
files. It can run without connecting to cloud accounts; registry or hosted
policy integrations may introduce external data handling.

## Use cases

- Review infrastructure changes in pull requests.
- Enforce approved policy-as-code checks before deployment.
- Identify configuration risks in supported manifests.

## Installation

Install Checkov in an isolated Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install checkov
```

The Python package is available on supported operating systems; use the
platform's virtual-environment activation command. Pin the package and
policy configuration in CI. Review whether policies are local or fetched
from an external registry.

## Usage

Checkov scans local infrastructure-as-code and policy files. Start with
version-specific help and run against a reviewed directory; cloud credentials
are not necessary for static local-file checks:

```bash
checkov -d ./infrastructure --framework terraform
```

## Command reference

| Option | Purpose |
|---|---|
| `-d <path>` | Select a local directory to scan. |
| `--framework <name>` | Limit analysis to a supported IaC framework. |
| `-f <file>` | Scan a specific file. |
| `--output <format>` | Select a supported output format. |
| `--output-file-path <path>` | Select a directory and file name for supported report formats. |
| `--soft-fail` | Report findings without failing the process; use only when policy allows. |

## Examples

```bash
checkov -d ./infrastructure --framework terraform
```

Scans the local `infrastructure` directory using Terraform checks and reports supported policy
findings. This static scan does not query a cloud account. Review each
finding against the deployment context and the policy version used.
The directory may contain multiple IaC frameworks; use the framework option
to make the scope explicit and avoid interpreting skipped files as passing.

## Recommended workflow

1. Identify the IaC directories, frameworks, and policy baseline used by the build.
2. Run the same pinned Checkov version locally and in CI against the reviewed commit.
3. Trace each finding to its source resource and policy; document narrowly scoped exceptions with an owner and expiry.
4. Verify the corrected plan or manifest in CI before deployment, rather than treating a passing scan as proof of cloud runtime posture.

## Requirements and dependencies

Local checks require Python and readable configuration files. Some framework
or registry integrations may need network access; cloud inventory features
can require provider credentials and permissions. Do not supply cloud
credentials for a local static scan.

## Limitations and troubleshooting

Check coverage varies by IaC framework, policy pack, and version. Static
analysis cannot see deployed runtime state, and custom suppressions can hide
regressions. Keep exceptions narrow and documented; validate against the
intended framework and source files instead of adding credentials or widening
cloud scope.

## Additional resources

- [Checkov documentation](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html)
- [Linux command reference](../Linux.md)

## Safety

Treat scanner output as findings for review. Avoid embedding cloud secrets in
manifests or CI logs.

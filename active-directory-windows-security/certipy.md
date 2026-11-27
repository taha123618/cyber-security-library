# Certipy

## Purpose

Certipy assesses Active Directory Certificate Services configuration and
identity-related risk. It supports authorized discovery, reporting, and
validation workflows.

## Overview

Certipy focuses on AD CS certificate-service configuration and provides
subcommands for discovery and assessment. Its output can expose directory,
template, and certificate metadata that should be treated as sensitive.

## Use cases

- Review certificate templates and AD CS configuration.
- Document and verify remediation of identity risks.
- Support an authorized Active Directory assessment.

## Installation

Certipy is a Python package. Use an isolated Python environment and install
the package documented by the upstream project:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install certipy-ad
```

On Windows, create and activate a virtual environment using the platform's
Python commands before installing `certipy-ad`. Check the repository for
supported Python versions and release-specific dependencies. Keep the
environment and any collected output restricted to the assessment team.
If the package is installed from source or a release artifact, verify the
publisher and version first; do not install it into a domain controller or
other production server.

## Usage

Certipy includes multiple subcommands for certificate-service assessment.
The scope and impact depend on the selected subcommand and options. Begin by
reviewing help; do not copy commands from a different domain or assessment:

```bash
certipy -h
```

## Command reference

| Reference | Purpose |
|---|---|
| `certipy -h` | List top-level subcommands and global options. |
| `certipy <subcommand> -h` | Display options for a specific subcommand without running an assessment. |
| `certipy find -h` | Review documented discovery options before an approved, scoped review. |
| Release notes | Check supported Python versions and changes to discovery/reporting syntax. |

## Examples

```bash
certipy find -h
```

Displays the discovery subcommand's help only; it does not connect to a
directory. Any actual directory query requires written authorization, a
designated test identity, and approval from the directory owner. This guide
does not include certificate abuse or credential-access procedures.
For a defensive configuration review, record the AD CS hosts and template
scope provided by the PKI owner, then compare any authorized inventory
report with the organization's certificate issuance baseline. Confirm
findings with the PKI owner before classifying a template as risky.

## Recommended workflow

1. Confirm which AD CS hosts, templates, and test identities are in scope with the PKI owner.
2. Use the approved discovery workflow to inventory template settings; do not attempt certificate abuse.
3. Compare observed settings with the organization's certificate issuance baseline.
4. Have PKI owners remediate and verify the specific configuration change, then record the tool version and evidence.

## Requirements and dependencies

Requires Python and network access to the authorized directory environment
for assessment workflows. Authentication requirements vary by subcommand and
configuration. Use a designated account and the minimum permissions approved
by the directory owner; never place passwords or hashes in shared command
history.

## Limitations and troubleshooting

Coverage depends on directory permissions, certificate-service configuration,
network visibility, and tool compatibility. Reports can include sensitive
identity and template data; findings must be validated by the PKI and identity
owners. Do not broaden permissions or scope to troubleshoot incomplete
results.

## Additional resources

- [Certipy repository](https://github.com/ly4k/Certipy)

## Safety

Directory and certificate data may be sensitive. Limit testing to approved
tenants and identities; coordinate any potentially disruptive validation.

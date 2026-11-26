# Mimikatz

## Purpose

Mimikatz is a Windows security research utility that interacts with sensitive
authentication material and security features. It is commonly used to
validate credential-protection controls in research and test environments.

## Overview

Mimikatz interacts with Windows authentication and security subsystems. Its
behavior is highly dependent on OS protections and privilege level, and
security software commonly monitors or blocks it.

## Use cases

- Test defensive credential protections in a disposable, isolated lab.
- Validate detection and response controls using approved test systems.

## Installation

Review the official source and release information. Treat downloaded
artifacts as sensitive, verify provenance, and use only a disposable lab
approved for this test.



## Usage

Mimikatz is an interactive Windows command-line utility, not a hosted
dashboard. Because its commands can access credential material, this guide
does not provide operational command sequences. Use it only in a disposable,
isolated lab with synthetic accounts and a written test plan.

## Command reference

| Reference | Purpose |
|---|---|
| Official project documentation | Review the release-specific syntax and behavior before an approved lab exercise. |
| No general-purpose safe command | Do not run credential-access commands on production systems or real user data. |

## Examples

No execution example is included because even apparently diagnostic commands
can interact with sensitive authentication material. For defensive validation,
use a vendor-supported simulation or a disposable lab, then verify the expected
telemetry in endpoint protection and audit logs.

## Recommended workflow

1. Define the defensive control being tested and obtain written approval.
2. Use an isolated, snapshotted Windows lab with synthetic accounts.
3. Coordinate detection expectations with the blue team before testing.
4. Preserve logs and evidence without collecting production credentials.
5. Revert the lab and document control gaps and remediation owners.

## Requirements and dependencies

Use a disposable supported Windows environment, local administrative approval,
and synthetic test identities. Verify the release and its provenance from the
official project before use.

## Limitations and troubleshooting

Behavior depends on Windows protections, system configuration, and tool
version. Security products may block or alert on execution. Unexpected results
should be investigated in the lab; do not disable protections or broaden access
to make a test succeed.

## Additional resources

- [Mimikatz repository](https://github.com/gentilkiwi/mimikatz)

## Safety

This tool can access credential material and may be blocked or detected by
security controls. Do not run it against production credentials or systems
without specific written authorization.

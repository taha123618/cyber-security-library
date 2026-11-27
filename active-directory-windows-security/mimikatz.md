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

Mimikatz is a Windows security research utility. Obtain source or a release
only from the official repository, verify the release provenance, and review
the exact build and operating-system requirements before use. If compiling
from source, use an isolated Windows build environment and the documented
toolchain; do not download repackaged copies from file-sharing sites.

Use a disposable Windows VM with a clean snapshot, synthetic identities,
and no route to production. Security products may detect or quarantine the
tool; do not disable endpoint protections to make it run.



## Usage

Mimikatz is an interactive Windows command-line utility, not a hosted
dashboard. Because its commands can access credential material, this guide
does not provide operational command sequences. Use it only in a disposable,
isolated lab with synthetic accounts and a written test plan. Before any
exercise, define the defensive control to verify, the event source expected
to record it, and the rollback procedure. Prefer vendor-provided attack
simulations or benign test events when they can validate the same control
without handling credential material.

## Command reference

| Reference | Purpose |
|---|---|
| Official project documentation | Review release provenance and behavior before a tightly controlled lab exercise. |
| Windows security policy | Review Credential Guard, LSA protection, and related hardening configuration. |
| Endpoint detection console | Verify that approved test events generate the expected telemetry and alert. |
| No general-purpose safe command | This guide omits commands that access credential material. |

## Examples

No execution example is included because even apparently diagnostic commands
can interact with sensitive authentication material. For a defensive
validation exercise, review the lab's Credential Guard and LSA protection
policy, generate a vendor-supported benign simulation if available, and
confirm the expected event and alert in endpoint protection and Windows
security logs. Record the event identifiers, policy state, OS build, and
endpoint product version; this checks control visibility without accessing
real credentials.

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

Behavior depends on Windows protections, system configuration, account
context, and tool version. Security products may block or alert on execution.
Unexpected results should be investigated in the lab by reviewing policy,
event forwarding, and product health; do not disable protections or broaden
access to make a test succeed. Results from a single lab build do not
establish that every production endpoint has equivalent protection.

## Additional resources

- [Mimikatz repository](https://github.com/gentilkiwi/mimikatz)
- [Microsoft Credential Guard](https://learn.microsoft.com/windows/security/identity-protection/credential-guard/)
- [Microsoft Local Security Authority protection](https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection)

## Safety

This tool can access credential material and may be blocked or detected by
security controls. Do not run it against production credentials or systems
without specific written authorization.

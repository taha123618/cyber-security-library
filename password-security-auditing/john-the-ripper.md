# John the Ripper

## Purpose

John the Ripper is a password security auditing toolkit with support for
multiple hash formats and configurable analysis modes.

## Overview

John the Ripper supports numerous hash and encrypted-file formats, with
features that vary between the core and jumbo builds. Use it only for
approved offline audits and protect any recovered credential material.

## Use cases

- Audit approved offline password hashes.
- Evaluate password policy and storage controls using test data.
- Recover organization-owned files where authorized.

## Installation

Use the official Openwall installation instructions and select a supported
build. Keep test hashes in a restricted workspace and document the authorized
source and retention period.



## Usage

List supported hash formats without attempting password guesses:

```bash
john --list=formats
```

## Command reference

| Command | Purpose |
|---|---|
| `john --list=formats` | List supported hash formats; does not attempt guesses. |

## Examples

```bash
john --list=formats
```

List hash formats supported by the installed John the Ripper build.

## Recommended workflow

1. Establish that the hash file is synthetic or explicitly approved and stored in a restricted location.
2. Confirm the format and tool build, then begin with a bounded policy-validation test.
3. Triage only aggregate outcomes and false matches; never move recovered secrets into tickets or chat.
4. Preserve sanitized methodology, rotate any real credential discovered through approved channels, and remove temporary files.

## Requirements and dependencies

Requires a supported John the Ripper build and compatible CPU or optional
accelerator support. Format and feature availability differ between the
jumbo and core builds. Use only offline test material explicitly authorized
for the audit and protect both input and output files.

## Limitations and troubleshooting

Audit results depend on the exact hash format, parameters, build features,
hardware, and approved time budget. Some formats require extra metadata or
configuration to interpret. Report aggregate policy weaknesses, not plaintext
credentials; rotate any credential inadvertently recovered during an
authorized exercise.

## Additional resources

- [John the Ripper project](https://www.openwall.com/john/)

## Safety

Do not use recovered credentials to access accounts. Restrict results and
follow the organization's credential rotation and incident-reporting process.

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
build. On Debian-derived Linux distributions the package is commonly
available as `john`; on macOS, use the official Homebrew formula if
available for the selected build. Windows users should use a verified
official or trusted distribution release and review its supported hash
formats. The Jumbo and core builds have different features and format
coverage. Keep test hashes in a restricted workspace and document the
authorized source and retention period.



## Usage

Inspect the build and its format support without attempting password guesses:

```bash
john --list=formats
john --list=build-info
```

## Command reference

| Command | Purpose |
|---|---|
| `john --list=formats` | List supported hash formats; does not attempt guesses. |
| `john --list=build-info` | Show build details supported by the installed version. |
| `john --help` | Display general usage information. |

## Examples

```bash
john --list=formats
john --list=build-info
```

These commands print format and build information only; neither accepts a
hash file nor attempts password guesses. Verify that a required format is
available in the installed build before preparing an approved offline audit.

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
configuration to interpret. Unsupported-format messages commonly indicate a
core/Jumbo feature difference or incorrect input identification; validate
the format using test material and official documentation. Report aggregate
policy weaknesses, not plaintext credentials; rotate any credential
inadvertently recovered during an authorized exercise.

## Additional resources

- [John the Ripper project](https://www.openwall.com/john/)

## Safety

Do not use recovered credentials to access accounts. Restrict results and
follow the organization's credential rotation and incident-reporting process.

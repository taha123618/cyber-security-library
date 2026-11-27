# Gitleaks

## Purpose

Gitleaks detects likely secrets in source trees and Git history. It can be
integrated into local checks and CI workflows.

## Overview

Gitleaks applies secret-detection rules to files and Git history. Redaction,
allowlists, and report formats control result handling but do not invalidate
credentials already exposed in repository history.

## Use cases

- Prevent accidental secrets from entering a repository.
- Scan approved codebases during security reviews.
- Identify historical credentials that need revocation.

## Installation

On macOS or Linux with Homebrew:

```bash
brew install gitleaks
```

Other supported operating systems can use official release binaries or the
installation methods in the upstream repository. Pin the version and
configuration in CI. Use redacted output in shared logs and restrict access
to any full reports.

## Usage

Gitleaks has separate modes for scanning a working directory and Git history.
Use it only on repositories you are authorized to review. A working-tree
scan can be run with:

```bash
gitleaks dir . --redact
```

## Command reference

| Command or option | Purpose |
|---|---|
| `gitleaks dir <path>` | Scan files in a directory. |
| `gitleaks git <path>` | Scan Git history for detected secrets. |
| `--redact` | Redact detected secret values from output. |
| `--report-format <format>` | Select a supported report format. |
| `--report-path <file>` | Write the report to a designated path. |
| `--config <file>` | Use a reviewed rules/configuration file. |
| `--baseline-path <file>` | Compare findings against a reviewed baseline where supported. |

## Examples

```bash
gitleaks dir . --redact
```

Scans the current working tree and redacts detected secret values in output.
To review history, use the `git` mode described by the installed version.
If a real credential is identified, revoke it first; do not rely on deleting
or rewriting a commit to invalidate it. In CI, scan the intended checkout
and preserve redacted reports; use a baseline only to manage known legacy
findings, not to suppress new results silently.

## Recommended workflow

1. Decide whether the change requires a working-tree scan, a commit scan, or a full-history review.
2. Run the pinned ruleset in pre-commit or CI with redaction enabled for shared logs.
3. Treat a confirmed credential as exposed: rotate it and investigate access before considering repository cleanup.
4. Re-scan the affected history and record any allowlist entry with a narrow pattern, justification, and owner.

## Requirements and dependencies

Requires access to a local working tree or Git repository. CI integrations
need a pinned binary/container version, configuration, and narrowly scoped
repository permissions. Protect reports and logs because path names and
surrounding context may still be sensitive even when values are redacted.

## Limitations and troubleshooting

Pattern matching can miss secrets encoded or transformed in unusual ways and
can flag test fixtures. Review findings against the exact commit and
surrounding file context without copying secret values into tickets. Avoid
broad allowlists that conceal future incidents. A repository scan does not
revoke or rotate credentials; use the organization's secret response process.

## Additional resources

- [Gitleaks documentation and repository](https://github.com/gitleaks/gitleaks)
- [Linux command reference](../Linux.md)

## Response to findings

If a real secret is found, revoke or rotate it and investigate exposure.
Removing a commit does not invalidate a credential that may already have been
copied.

# Semgrep

## Purpose

Semgrep performs static analysis using configurable rules across supported
programming languages. Rules can detect common bug patterns and security
issues.

## Overview

Semgrep matches source code against language-aware rules and can trace
selected data flows. Rule packs, parser support, and configuration define
which findings are emitted.

## Use cases

- Provide developer feedback during local development and code review.
- Run scoped security checks in CI.
- Enforce organization-maintained rules and secure coding patterns.

## Installation

Install Semgrep using an isolated Python environment or an official package
manager. With `pipx` on Linux or macOS:

```bash
pipx install semgrep
```

On macOS, Homebrew is another option:

```bash
brew install semgrep
```

For Windows, use the current official installation guidance. Pin the CLI and
rules in CI. Review whether a configuration fetches managed rules or sends
source data to a hosted service.

## Usage

Semgrep scans source code with explicit rules or configurations. Start with
local, reviewed rules and the help output for the installed release:

```bash
semgrep --help
```

## Command reference

| Command or option | Purpose |
|---|---|
| `semgrep scan <path>` | Scan local source files. |
| `--config <path>` | Select a local ruleset or supported registry configuration. |
| `--error` | Return a failing exit status when findings are present; useful for CI gates. |
| `--json` | Emit machine-readable JSON output. |
| `--exclude <path>` | Exclude a reviewed path from analysis. |
| `--help` | Display available commands and options. |

## Examples

```bash
semgrep scan --config .semgrep.yml ./src
```

Assuming `.semgrep.yml` is a reviewed local rules file, this scans source
under `./src` and prints findings. Replace the config path with the rules
file or directory maintained for the project. This command does not test a
remote system. Keep exclusions narrow and document the reason for each
exception.

For a local CI check that produces a JSON report:

```bash
semgrep scan --config .semgrep.yml --error --json ./src > semgrep-results.json
```

This assumes the same local rules file exists. The command exits with a
non-zero status when it finds issues, so configure the CI job to preserve
that status while retaining the report as a protected artifact.

## Recommended workflow

1. Choose a maintained ruleset that matches the languages and frameworks in the repository.
2. Run Semgrep against the intended source revision locally or in a pinned CI environment.
3. Inspect the matched code and rule rationale; tune project rules or suppressions only with reviewable justification.
4. Re-run the same ruleset after remediation and keep rule/version metadata with the result. Protect reports because source paths and matched code can be sensitive.

## Requirements and dependencies

Requires a supported Semgrep binary and source language parser. Some registry
rules or hosted features need internet access and an account; local rule
execution can be used where policy requires source to remain on-premises.
Protect CI tokens and scan reports.

## Limitations and troubleshooting

Static rules can produce false positives and cannot prove runtime
exploitability. Language and rule coverage vary; custom suppressions can hide
real defects. Review findings against the exact commit and rule version, and
do not widen paths or permissions to resolve parser issues.

## Additional resources

- [Semgrep documentation](https://semgrep.dev/docs/)
- [Linux command reference](../Linux.md)

## Result handling

Treat findings as candidates for triage, not confirmed vulnerabilities.
Validate affected code paths and document accepted false positives.

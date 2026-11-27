# Bandit

## Purpose

Bandit performs static checks for common security issues in Python source
code.

## Overview

Bandit parses Python source and applies checks for potentially risky coding
patterns. It does not execute the program or assess dependencies and runtime
configuration.

## Use cases

- Add a lightweight Python security check to local development.
- Include Python-focused checks in CI and code review.
- Identify patterns that need manual security analysis.

## Installation

Bandit is a Python package. Install it in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install bandit
```

The same Python package works on supported Linux, macOS, and Windows
interpreters; use the relevant environment activation command on Windows.
Pin the version in project tooling and maintain the configuration alongside
the code.

## Usage

Bandit analyzes local Python source and can emit text or machine-readable
reports. Start with the installed command's help and choose the project's
actual source path:

```bash
bandit -r ./src -f json -o ./reports/bandit.json
```

## Command reference

| Option | Purpose |
|---|---|
| `-r <path>` | Recursively analyze Python files under a path. |
| `-f <format>` | Select output format, such as `json` or `txt`. |
| `-o <file>` | Write results to a file. |
| `-c <file>` | Load project configuration. |
| `-ll` | Report findings at medium severity and above. |
| `-ii` | Report findings at medium confidence and above. |
| `-s <test IDs>` | Skip specific checks; document and review any exclusions. |

## Examples

```bash
bandit -r ./src -f json -o ./reports/bandit.json
```

Scans Python files under `./src` and writes machine-readable findings to the
reports directory. Create that directory before running if it does not
exist. The command does not execute the application or contact external
systems. Review the report for the affected file, line, and rule ID; choose
severity and confidence filters in consultation with the team's triage
policy. Do not ignore a finding solely because a filter would hide it.

## Recommended workflow

1. Define the Python source paths and exclude generated or vendored files using reviewed project configuration.
2. Run Bandit in a local or CI job pinned to the team's supported version and baseline.
3. Review findings in context, prioritize reachable security-sensitive code, and justify any suppression with an owner.
4. Re-run on the same commit after the fix and retain machine-readable results with the build.

## Requirements and dependencies

Requires Python and readable source files; no runtime deployment or network
access is required for local scanning. CI integration should pin Bandit and
store reports as build artifacts with appropriate access restrictions.

## Limitations and troubleshooting

Static rules can miss runtime behavior and may report patterns that are safe
in the application's context. Python-version support and plugin/rule coverage
affect results. Review findings against the exact revision and rule ID.
If a result appears inconsistent, confirm the same interpreter, Bandit
version, configuration file, and scanned source set before changing a
suppression; avoid broad exclusions that hide issues in future changes.

## Additional resources

- [Bandit documentation](https://bandit.readthedocs.io/en/latest/)
- [Linux command reference](../Linux.md)

## Result handling

Review findings in application context; static checks may produce false
positives or miss issues requiring runtime analysis.

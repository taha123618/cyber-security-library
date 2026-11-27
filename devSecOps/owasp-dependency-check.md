# OWASP Dependency-Check

## Purpose

OWASP Dependency-Check identifies known vulnerabilities in application
dependencies by mapping package evidence to vulnerability data.

## Overview

Dependency-Check identifies dependency evidence in projects and maps it to
known vulnerability data. Package analyzers and integrations determine
coverage for each build ecosystem.

## Use cases

- Inventory and assess dependencies during builds.
- Identify vulnerable direct and transitive components.
- Support release review and remediation tracking.

## Installation

The standalone CLI requires a supported Java runtime. Download the current
release from the official project, extract it, and invoke
`bin/dependency-check.sh` on Linux/macOS or `bin/dependency-check.bat` on
Windows. Confirm the runtime and CLI are available:

```bash
dependency-check.sh --version
```

Maven and Gradle users can use the corresponding official plugins instead of
managing a separate CLI. Pin the tool or plugin version in repeatable builds.
Keep vulnerability data current and configure network access, cache, and
suppression review.

## Usage

Dependency-Check is a command-line software composition analysis tool. Point
it at a local project or build artifact, select an output format, and review
the report with the package owner. Database updates may require network access;
the first scan may take longer while data is downloaded. For repeatable CI
jobs, define when data is refreshed and how approved snapshots are provided.

## Command reference

| Option | Purpose |
|---|---|
| `--scan <path>` | Select the local project or artifact to analyze. |
| `--exclude <pattern>` | Exclude a reviewed path pattern from analysis. |
| `--format <format>` | Choose a supported report format, such as `HTML` or `JSON`. |
| `--out <path>` | Choose the report directory or, for a single format, report file. |
| `--project <name>` | Label the scan in generated reports. |
| `--help` | Display options supported by the installed version. |

## Examples

```bash
dependency-check.sh --scan ./project --format HTML --out ./reports
```

This analyzes the local `./project` directory and writes an HTML report under
`./reports`. The first run may download or update vulnerability data; review
the configured data sources and protect reports before sharing them.

For CI, a machine-readable report can be written with:

```bash
dependency-check.sh --scan ./project --format JSON --out ./reports/dependency-check.json
```

Check the installed release's exit-code and suppression options before using
the result as a build gate; a report is evidence for triage, not a substitute
for validating component identity and impact.

## Recommended workflow

1. Point the scanner at the project manifests or build output that represents the release.
2. Update and cache vulnerability data through the approved CI process, accounting for feed update time.
3. Review dependency matches and evidence; suppress only verified false positives with a reason and review date.
4. Compare reports across the same branch and scanner/database versions, then confirm resolved components in the rebuilt artifact. Retain the report with the build record and restrict access to sensitive inventory details.

## Requirements and dependencies

The CLI requires a supported Java runtime; Maven and Gradle integrations
require their respective build tools. Vulnerability data updates need
approved network access or a configured local data directory. Pin tool and
plugin versions, and protect reports and cache data.

## Limitations and troubleshooting

Dependency-Check relies on package evidence and vulnerability data matching;
unsupported or ambiguous package metadata can lead to false positives or
misses. It does not assess runtime reachability. Validate component identity
and version, check data-update status, and use documented suppressions with
review and expiry.

## Additional resources

- [OWASP Dependency-Check project](https://owasp.org/www-project-dependency-check/)

## Result handling

Verify package identity, version, and reachability before prioritizing a
finding. Document suppressions and revisit them as dependencies change.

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

Follow the official project documentation for supported build integrations.
Keep vulnerability data current and configure network access, cache, and
suppression review.



## Usage

Dependency-Check is a command-line software composition analysis tool. Point
it at a local project or build artifact, select an output format, and review
the report with the package owner. Database updates may require network access;
pin the tool and database policy in repeatable CI jobs.

## Command reference

| Option | Purpose |
|---|---|
| `--scan <path>` | Select the local project or artifact to analyze. |
| `--format <format>` | Choose a supported report format, such as `HTML` or `JSON`. |
| `--out <path>` | Choose the report output location. |
| `--help` | Display options supported by the installed version. |

## Examples

```bash
dependency-check.sh --scan ./project --format HTML --out ./reports
```

This analyzes the local `./project` directory and writes an HTML report under
`./reports`. The first run may download or update vulnerability data; review
the configured data sources and protect reports before sharing them.

## Recommended workflow

1. Point the scanner at the project manifests or build output that represents the release.
2. Update and cache vulnerability data through the approved CI process, accounting for feed update time.
3. Review dependency matches and evidence; suppress only verified false positives with a reason and review date.
4. Compare reports across the same branch and scanner/database versions, then confirm resolved components in the rebuilt artifact.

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

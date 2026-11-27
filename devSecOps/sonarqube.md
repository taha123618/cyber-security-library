# SonarQube

## Purpose

SonarQube provides continuous code-quality and security analysis using
language-specific rules, project reports, and quality gates.

## Overview

SonarQube stores project analyses and applies configured quality and security
rules to source code. Quality Gates summarize policy status for a particular
analysis rather than proving the absence of defects.

## Use cases

- Run SAST and maintainability checks during development.
- Track issues across repositories and releases.
- Enforce agreed quality gates in CI.

## Installation

Choose SonarQube Server or SonarQube Cloud and follow the official
deployment guide for the selected edition. Self-managed Server requires a
supported operating system, Java/runtime and database versions for that
release, persistent storage, and a supported installation method such as
the official container image or package. Do not expose an evaluation
instance publicly.

Install the matching scanner for the project's build system. For local
development, the SonarScanner CLI can be installed from the official
release for Linux, macOS, or Windows; Maven and Gradle projects can use
their documented scanner integrations instead. Secure the server, use
project-scoped tokens with minimum permissions, and plan upgrades and
backups.



## Usage

For a simple CLI scan, define a project key and source directory, configure
the server URL, and pass an analysis token through the supported secret
environment variable or CI secret store. A scanner analyzes the checked-out
source; it does not deploy or execute the application. Review analysis
completion and the Quality Gate in SonarQube rather than assuming the CLI
exit alone means all expected files were analyzed.

## Command reference

| Scanner property or UI area | Purpose |
|---|---|
| `sonar.projectKey` | Stable project identifier used to associate analyses. |
| `sonar.sources` | Source directories included in analysis. |
| `sonar.host.url` | SonarQube Server URL for a self-managed deployment. |
| `SONAR_TOKEN` | Recommended environment variable for a scanner token; store it as a secret. |
| Projects | Review project and analysis history. |
| Rules and quality profiles | Manage the checks applied to a project. |
| Issues and Quality Gate | Triage findings and release status. |

## Examples

From a test repository with the matching SonarScanner installed, run:

```bash
SONAR_TOKEN="$SONAR_TOKEN" sonar-scanner \
  -Dsonar.projectKey=sample-app \
  -Dsonar.sources=src \
  -Dsonar.host.url=http://localhost:9000
```

This submits source analysis for `src` to a local test server. In practice,
inject `SONAR_TOKEN` from a secret manager or CI secret rather than typing
or echoing it in a shell; confirm `src` is the intended source set and
exclude generated or vendored content using the project's reviewed
configuration. Open the resulting analysis in the UI and review a finding's
source location and rule. Verify the analyzed commit and Quality Gate before
treating the result as release evidence.

## Recommended workflow

1. Bind the project to the correct repository and branch and confirm the language analyzer configuration.
2. Run analysis in CI using a scoped token stored in the pipeline secret manager.
3. Review new issues and quality-gate failures with developers, separating security findings from maintainability metrics.
4. Confirm the gate on the exact merge commit and restrict project permissions and retention to organizational policy.

## Requirements and dependencies

Requires a supported SonarQube Server or Cloud setup, compatible database and
server resources for self-hosted deployments, and a scanner integrated with
the project's build. Language analysis and security features depend on
edition and plugin support. Use short-lived CI tokens with minimum project
permissions.

## Limitations and troubleshooting

Analysis is limited by language support, configured rules, build artifacts,
and edition features. Static findings can be false positives and cannot
confirm runtime exploitability. Verify the analyzed commit and quality
profile; tune exceptions narrowly and review them periodically.

## Additional resources

- [SonarQube Server documentation](https://docs.sonarsource.com/sonarqube-server/)

## Result handling

Tune quality gates to the organization's risk model and review findings
before blocking or approving releases.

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

Follow the official deployment guide and select a supported edition and
hosting model. Secure the server, configure project tokens with least
privilege, and plan upgrades and backups.



## Usage

Use the SonarQube project interface to review analysis status, quality profiles, security findings, and Quality Gate results. Configure scanner access through an approved CI identity and protect tokens.

## Command reference

| UI area | Purpose |
|---|---|
| Projects | Review project and analysis history. |
| Rules and quality profiles | Manage the checks applied to a project. |
| Issues and Quality Gate | Triage findings and release status. |

## Examples

Open a test project after a CI analysis and review one finding with its source location and rule. Verify the analyzed commit and Quality Gate before treating the result as release evidence.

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

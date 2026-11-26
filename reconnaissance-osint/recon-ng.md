# Recon-ng

## Purpose

Recon-ng is a modular reconnaissance framework with workspaces, source
integrations, and structured collection workflows.

## Overview

Recon-ng organizes module output in a local relational workspace, allowing
analysts to separate investigations and preserve source relationships.
Module availability and collection behavior depend on provider integration.

## Use cases

- Organize repeatable passive OSINT research for an authorized organization.
- Keep collection results separated by case or assessment.
- Enrich an asset inventory using approved public data sources.

## Installation

Use the maintained project installation instructions for the chosen OS.
Recon-ng is Python-based; install it in a dedicated virtual environment or
use a trusted distribution package. Verify release and module compatibility.
Some modules depend on API keys and provider-specific terms; keep credentials
in the framework's protected key store, not in shell history or reports.

## Usage

Recon-ng is primarily an interactive framework that stores data in separate
workspaces. Start it without loading modules, then inspect built-in help and
marketplace metadata before installing a module:

```bash
recon-ng -h
```

## Command reference

| Console command | Purpose |
|---|---|
| `workspaces create <name>` | Create an isolated local workspace. |
| `workspaces list` | List local workspaces. |
| `marketplace search <term>` | Search module metadata. |
| `marketplace info <module>` | Review module behavior and requirements. |
| `keys list` | List configured provider-key names without displaying secret values. |
| `help` | Show console commands. |

## Examples

```text
recon-ng
recon-ng > workspaces create authorized-osint-review
recon-ng > marketplace search domains
```

This creates a local workspace and searches module metadata; it does not
collect data from a provider. Before running any module, read its code or
documentation, confirm the provider terms, and check the organization scope.

## Recommended workflow

1. Create a separate workspace for the approved assessment and record the target scope.
2. Review module inputs, network behavior, and provider terms before enabling a module or adding an API key.
3. Run only the modules needed for the question, preserving source and timestamp metadata.
4. Export a minimal report, protect credentials and results, and remove the workspace when retention expires.

## Requirements and dependencies

Requires a supported Python runtime and local storage for workspace data.
Provider modules may require internet access, API keys, or paid plans. Keep
workspace databases and exported reports access-controlled.

## Limitations and troubleshooting

Module availability and output vary with provider changes, API quota, and
framework version. Data can be stale or incorrectly attributed. Keep source
provenance and collection timestamps with results; do not broaden workspace
scope to troubleshoot missing data.

## Additional resources

- [Recon-ng repository and documentation](https://github.com/lanmaster53/recon-ng)

## Safety and data handling

Use a workspace scoped to the authorized organization and limit collection to
information needed for the assessment.
